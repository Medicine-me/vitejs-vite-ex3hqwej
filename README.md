```mermaid
graph TD
    subgraph Med["Médico"]
        A1[Atención Médica y Prescripción] --> A2[Definir indicación, dosis, dilución,<br>velocidad y exámenes si aplican]
    end

    subgraph Farm["Bioquímico Farmacéutico"]
        B1[Validación de la Prescripción] --> B2[Verificar antecedentes y<br>Despacho de Medicación]
    end

    subgraph Enf["Enfermería"]
        C1[Preparación de Seguridad:<br>Verificar Hierro Sacarosa y<br>Kit de Código Azul]
        C2[Inicio de Infusión:<br>Lenta primeros 10 min con<br>observación visual directa]
        C3[Vigilancia Activa:<br>Identificar disnea, dolor torácico,<br>hipotensión o prurito]
        C4{¿Sospecha de<br>reacción?}
        C5[Proceder a Sección 8B:<br>Protocolo de Emergencia]
        C6[Finalización:<br>Concluir tiempo programado<br>y registrar tolerancia]
    end

    subgraph Pac["Paciente"]
        D1[Recepción de Medicación]
        D2((Terminar))
    end

    A2 --> B1
    B2 --> C1
    C1 --> C2
    C2 --> C3
    C3 --> C4
    C4 -- Sí --> C5
    C4 -- No --> C6
    C6 --> D1
    D1 --> D2
```
