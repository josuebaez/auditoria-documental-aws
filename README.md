# Auditoría documental en AWS

[![Pruebas](../../actions/workflows/pruebas.yml/badge.svg)](../../actions/workflows/pruebas.yml)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-%E2%89%A51.10-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Batch%20%C2%B7%20S3%20%C2%B7%20SQS%20%C2%B7%20Bedrock-FF9900?logo=amazonwebservices&logoColor=white)

Audita en la nube de Amazon los expedientes en PDF que sustentan cada factura (entregables,
complementos, recibos, actas…) y entrega un **Excel de auditoría listo para corregir**, con
cada hallazgo, su página, su cita textual, la acción correctiva y una captura.

Basta con **subir los PDF a una carpeta de Google Drive**: un vigía en la PC de la oficina los
detecta, la nube los revisa con reglas propias y con inteligencia artificial (Claude en
Amazon Bedrock), y el Excel vuelve a la misma carpeta de Drive.

![Panel de monitoreo (datos de ejemplo)](docs/img/panel.png)

---

## Qué hace

| | |
|---|---|
| **Revisión determinista** | Código propio con los criterios del catálogo: forma del expediente, cuentas e IVA contra la Gobernanza, fechas, datos cruzados, títulos copiados del CFDI, patrones fijos. Gratuita. (El Motor ya no participa; se puede reactivar con `usar_motor: true`.) |
| **Revisión con IA** | Claude lee cada folio completo y revisa lo que necesita criterio: redacción, coherencia con el concepto facturado, evidencia genérica, imágenes y diagramas. **Cada hallazgo trae una cita que se comprueba contra el PDF**; lo que no se puede comprobar se descarta. |
| **Contraste con la Gobernanza** | Cada PDF se liga a su factura (proveedor + folio) en el Excel de Gobernanza del cliente: la auditoría compara contra el registro oficial, no contra quien generó el documento. |
| **Página, imágenes y logos por código** | Texto o tablas fuera de la hoja, textos encimados, imágenes repetidas en el lote, firmas repetidas o encimadas, y logo de otro proveedor del cliente (logos fuente en `<cliente>/_LOGOS`). Sin costo de IA. |
| **Versiones** | Solo se vuelve a revisar lo que cambió; lo no corregido se arrastra; las copias exactas se pagan una vez. |
| **Excel oficial y de revisión** | Hallazgos con acción correctiva y captura (con recuadro rojo sobre la cita), masivos, folios, control de falsos positivos, comparativo entre versiones. |
| **Vigía de Drive** | Detecta lo que se sube, espera a que termine de sincronizar, junta documentos para ahorrar y avanza cada lote solo. Avisos de Windows. |
| **Empresas nuevas** | Una carpeta nueva se audita de inmediato como empresa provisional, y se da de alta oficialmente con una sola confirmación (s/n). |
| **Control de gasto** | Límite diario y mensual por empresa, freno antes de mandar a la IA, presupuestos de AWS con corte automático. |
| **Panel** | Gasto contra límites, costo por documento, avance de cada periodo, alertas y máquinas encendidas, en el navegador. |

## Cómo funciona

```mermaid
flowchart LR
    subgraph Oficina["PC de la oficina"]
        D["Google Drive<br/>AUDITORIA_NUBE/&lt;empresa&gt;/&lt;periodo&gt;"]
        V["Vigía<br/>(cada 10 min)"]
        P["Panel web"]
    end
    subgraph AWS["AWS"]
        S3[("S3<br/>un almacén por empresa")]
        Q["SQS<br/>fila por empresa"]
        L["Despachador<br/>(Lambda, cada minuto)"]
        B["AWS Batch<br/>máquinas temporales"]
        BR["Bedrock<br/>Claude"]
        DB[("DynamoDB<br/>avance y gasto")]
    end
    D -- "PDF nuevos + Gobernanza" --> V
    V -- "sube y encola" --> S3 & Q
    L -- "enciende" --> B
    Q --> B
    B -- "1ª revisión: Motor" --> S3
    B -- "2ª revisión" --> BR
    B -- "Excel" --> S3
    B --> DB
    S3 -- "Excel" --> V
    V -- "&lt;empresa&gt;/_RESULTADOS" --> D
    DB --> P
```

1. Se sube a Drive `AUDITORIA_NUBE/<EMPRESA>/<PERIODO>/<PROVEEDOR>/*.pdf` con la
   `GOBERNANZA_*.xlsx` del periodo.
2. El vigía comprueba que cada PDF ya no esté cambiando, que su folio tenga ENTREGABLE y que
   tenga factura en la Gobernanza; arma el plan y sube la versión siguiente (`v01`, `v02`…).
3. En AWS, el despachador enciende máquinas solo cuando hay trabajo y las apaga al terminar.
   Corre la primera revisión (Motor), después la IA y arma el Excel.
4. El Excel llega a `AUDITORIA_NUBE/<EMPRESA>/_RESULTADOS/<lote>/<versión>/`.

## Costos de referencia

Medidos en pruebas con lotes reales de 14 a 49 documentos (Claude Sonnet, llamadas directas):

| Concepto | Costo |
|---|---|
| Infraestructura sin lotes | ~5 USD/mes |
| IA por documento (lotes < 100 PDF) | ~0.055–0.065 USD |
| IA por documento (lotes ≥ 100 PDF, Bedrock por lotes) | ~mitad del anterior |
| Máquinas (por lote de ~50 PDF) | centavos |
| Tiempo: 3 empresas × ~45 PDF, una sola máquina | ~30 min |

## Manuales

| Documento | Para quién |
|---|---|
| [Manual de usuario](docs/MANUAL_USUARIO.md) | Quien opera: subir lotes, seguir el avance, leer el Excel. |
| [Manual técnico](docs/MANUAL_TECNICO.md) | Quien instala y mantiene: piezas de la nube, instalación paso a paso, vigía de Drive, alta de empresas, gasto, seguridad y solución de problemas. |
| [Catálogos de auditoría](worker/auditor/perfiles/README.md) | Cómo actualizar el catálogo (los puntos que se auditan) sin tocar el código. |
| [Respaldo](oficina/RESPALDO.md) | Respaldo nocturno de la PC de la oficina. |
| [Uso desde un asistente](oficina/HERMES.md) | Cómo un asistente automatizado usa las herramientas de la oficina. |

## Contenido del repositorio

```
infra/            Terraform: almacenes, filas, máquinas (AWS Batch), despachador (Lambda),
                  permisos por empresa, presupuestos con corte automático y alarmas.
  estado/         Almacén del estado de Terraform (se crea una vez, antes que todo).
  lambda/         Despachador: enciende máquinas y vigila los trabajos de la IA.
worker/           Imagen Docker de las máquinas: Motor, primera y segunda revisión, Excel.
  auditor/        Código de las revisiones y del Excel.
    perfiles/     Catálogos de auditoría (YAML), versionados.
oficina/          Herramientas de la PC de la oficina:
  oficina.py      subir, encolar, resultados, estado, costos, catálogos, revisión.
  vigia.py        vigía de Google Drive (se programa cada 10 min).
  gobernanza.py   plan y universo del Motor a partir de la Gobernanza.
  alta.py         alta oficial de empresas nuevas (s/n).
  panel.py        panel web; monitor.py es la versión de terminal.
  ciclo.py        ciclo completo de un lote con un comando (sin vigía).
pruebas/          Pruebas que simulan AWS en la PC, sin gastar.
docs/             Manuales.
```

## Inicio rápido

La instalación completa está en el [manual técnico](docs/MANUAL_TECNICO.md#5-instalación-desde-cero).
En resumen:

```bash
# 1. Nube (una vez)
cd infra/estado && terraform init && terraform apply
terraform output -raw backend_hcl > ../backend.hcl && cd ..
cp terraform.tfvars.example terraform.tfvars          # región, correos, modelo, empresas y límites
terraform init -backend-config=backend.hcl && terraform apply

# 2. Imagen de las máquinas
cd ../worker && ./build_push.sh <carpeta-del-Motor> && cd ../infra && terraform apply

# 3. Oficina
cd ../oficina && pip install -r requirements.txt
terraform -chdir=../infra output -json config_oficina > infra.json
cp oficina.example.yaml oficina.yaml                  # rutas, Drive y empresas del vigía
python monitor.py --una-vez                           # comprobar la conexión
python vigia.py --simular                             # qué auditaría, sin gastar
python panel.py                                       # panel en http://localhost:8765
```

## Pruebas

```bash
pip install -r pruebas/requirements.txt
python -m pytest -q
```

Simulan S3, SQS, DynamoDB y Bedrock con `moto`: reintentos sin cobro doble, documentos que la
IA no alcanzó a analizar, versiones, imágenes repetidas, respuestas cortadas de la IA, el vigía
de Drive y el alta de empresas. `prueba_local.py` y `prueba_lote_real.py` corren además el Motor
real sobre un lote (sin AWS). GitHub Actions las corre en cada cambio, junto con
`terraform fmt` y `terraform validate`.

## Seguridad y datos

- Nada es público: almacenes cifrados, solo conexiones seguras, máquinas sin puertos de entrada.
- Permisos mínimos y separación por empresa: la máquina de una empresa no ve nada de otra.
- Fuera del repositorio (`.gitignore`): `terraform.tfvars`, `oficina.yaml`, `infra.json`,
  `backend.hcl`, el estado de Terraform, la carpeta del Motor, bitácoras y resultados.
- Los nombres de empresas y proveedores en el código y las pruebas son de ejemplo.

---

Uso interno. Todos los derechos reservados.
