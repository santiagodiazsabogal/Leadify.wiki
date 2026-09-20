# Diagramas del Sistema

Seis vistas del mismo sistema, de lo más general a lo más concreto.

## 1. El recorrido del usuario

Del visitante anónimo a la cita agendada.

```mermaid
flowchart TD
    A["Visitante llega a la<br/>página de la constructora"] --> B["Formulario: 7 preguntas<br/>El plano se arma al responder"]
    B --> C{"¿Datos de contacto<br/>y consentimiento?"}
    C -->|No| B
    C -->|Sí| D["POST /api/recomendar"]
    D --> E["18 proyectos ordenados,<br/>cada uno con su %"]
    E --> F["La persona elige uno"]
    F --> G{"Calificación<br/>del lead"}
    G -->|Listo para asesor| H["POST /api/llamar<br/>Dapta confirma y agenda"]
    G -->|En maduración| I["Queda en la base<br/>para seguimiento"]
    H --> J["El asesor recibe el lead<br/>con la cita puesta"]
```

## 2. Componentes

Qué habla con qué.

```mermaid
flowchart LR
    subgraph NAV["Navegador"]
        Q["Formulario<br/>(7 preguntas + plano)"]
        M["Leaflet + Photon<br/>mapa y lugares"]
    end
    subgraph API["Demo/backend/api - FastAPI"]
        H["/api/health"]
        CAT["/api/catalogos"]
        BAR["/api/barrios"]
        REC["/api/recomendar"]
        LLA["/api/llamar"]
    end
    subgraph MOT["Demo/backend/Model - el motor"]
        P["pipeline.recomendar()"]
        MO["modelo.py<br/>filtro + NearestNeighbors"]
        CO["cota_minima.py<br/>años de pago y cota"]
        CA["catalogos.py<br/>ids y grafo de localidades"]
        GB["grafo_barrios.py<br/>1.164 barrios, km"]
    end
    subgraph DAT["Datos (JSON versionados)"]
        D1["proyectos_model.json"]
        D2["historial_simulado.json"]
        D3["barrios_bogota.json"]
    end
    SCR["scraping/<br/>4 constructoras"] --> D0["proyectos_bogota.json"]
    D0 --> PREP["prep.py"] --> D1
    Q --> REC
    Q --> CAT
    Q --> BAR
    Q --> M
    REC --> P
    LLA --> DAPTA["Dapta<br/>agente de voz"]
    P --> MO --> CO
    MO --> CA
    MO --> GB
    MO --> D1
    MO --> D2
    GB --> D3
```

## 3. El pipeline de una recomendación

Las cuatro etapas, con lo que decide cada una.

```mermaid
flowchart TD
    F["Formulario<br/>15 campos"] --> V["leer_info_user()<br/>valida y separa"]
    V --> PF["primer_filtro()"]
    PF --> PF1{"¿30 candidatos<br/>o más?"}
    PF1 -->|No| EXP["Expandir por el grafo<br/>de localidades (BFS)"]
    EXP --> PF1
    PF1 -->|Sigue faltando| REL["Relajar: zonas comunes,<br/>luego habitaciones.<br/>El tipo NUNCA"]
    REL --> PF1
    PF1 -->|Sí| MOD["modelo()<br/>NearestNeighbors<br/>contenido + colaborativo<br/>+ esfuerzo de pago"]
    MOD --> TOP["Top 18"]
    TOP --> COTA["Cota_minimaBG()<br/>años de pago y<br/>cota de 50 millones"]
    COTA --> POST["post_arreglos()<br/>score → porcentaje"]
    POST --> R["18 proyectos<br/>con su %"]
```

## 4. Modelo de datos

Las entidades que se acordaron en el Daily 2. En el demo viven como JSON; la
base relacional es el paso siguiente.

```mermaid
erDiagram
    LEAD ||--|| PERFIL : "responde"
    LEAD ||--o{ RECOMENDACION : "recibe"
    LEAD ||--o{ CITA : "agenda"
    PROYECTO ||--o{ TIPOLOGIA : "ofrece"
    PROYECTO ||--o{ RECOMENDACION : "aparece en"
    LOCALIDAD ||--o{ PROYECTO : "ubica"
    LOCALIDAD ||--o{ BARRIO : "contiene"
    BARRIO ||--o{ PROYECTO : "ubica"

    LEAD {
        int id
        string nombres
        string apellidos
        string correo
        string telefono
        bool afiliado
        bool consentimiento
        string calificacion "listo_para_asesor | en_maduracion"
    }
    PERFIL {
        int tipo_vivienda "0 No VIS, 1 VIS"
        int salario "tramo 1-4 en SMMLV"
        int personas_a_cargo "1-4"
        int edad
        int numero_habitaciones "1-3"
        int piso "preferencia"
        string zonas_comunes "de las 25"
    }
    PROYECTO {
        int id_proyecto
        string nombre_proyecto
        string constructora
        string direccion
        int precio_desde_cop
        float area_desde_m2
        bool aplica_subsidio_caja
        float lat
        float lon
    }
    TIPOLOGIA {
        int habitaciones
        float area_m2
        string plano
    }
    RECOMENDACION {
        int posicion "1-18"
        int compatibilidad "%"
        float anos_de_pago
        bool alcanzable
        int cuota_mensual_cop
    }
    CITA {
        datetime fecha
        string estado
        string asesor
    }
```

## 5. Despliegue

```mermaid
flowchart LR
    subgraph GH["GitHub"]
        MAIN["rama main"]
        CI["Actions: verificación<br/>motor + documentación"]
    end
    subgraph RENDER["Render"]
        APISRV["leadify-api<br/>uvicorn · /api/health"]
    end
    subgraph EST["Servidor estático"]
        FRONT["Demo/frontend<br/>el formulario"]
    end
    NAV["Navegador"] --> FRONT
    FRONT -->|"/api/recomendar"| APISRV
    APISRV -->|"webhook"| DAPTA["Dapta<br/>DAPTA_FLOW_WEBHOOK_URL"]
    MAIN --> CI
    MAIN -.->|"despliegue manual"| APISRV
    DAPTA -->|"llamada"| TEL["Teléfono del lead"]
```

## 6. Los dos grafos de proximidad

El de localidades decide **quién entra**; el de barrios, **qué tan cerca
queda**. Este es el primero, visto desde Fontibón: un BFS por niveles que se
detiene en cuanto hay candidatos suficientes, pero nunca a mitad de un nivel.

```mermaid
flowchart TD
    F["Fontibón<br/>d = 0"] --- K["Kennedy"]
    F --- E["Engativá"]
    F --- T["Teusaquillo"]
    F --- PA["Puente Aranda"]
    K --- BO["Bosa<br/>d = 2"]
    K --- TU["Tunjuelito"]
    E --- SU["Suba"]
    E --- BU["Barrios Unidos"]
    T --- CH["Chapinero"]
    T --- SF["Santa Fe"]
    PA --- MA["Los Mártires"]
    PA --- AN["Antonio Nariño"]
    PA --- CB["Ciudad Bolívar"]
```

| | Localidades | Barrios |
|---|---|---|
| Nodos | 20 | 1.164 sectores catastrales |
| Aristas | 43 | 3.446 |
| Peso | 1 (se cuentan saltos) | kilómetros entre centroides |
| Algoritmo | BFS por niveles | Dijkstra |
| Diámetro | 5 saltos | — (mediana de arista: 0,71 km) |

Dentro de una misma localidad la diferencia es grande: en Suba, que concentra
31 de los 96 proyectos, dos barrios pueden estar a 8 km. Para el grafo de
localidades los dos están "en Suba"; para el de barrios, no.
