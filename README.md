# Actividad 10 - Conciencia digital, algoritmos y marco legal

**Materia:** Laboratorio de Programación (LPR 5.° año, 3.ª división, grupos A-B)  
**Institución:** E.E.S.T N°1 "Eduardo Ader" Vicente López  
**Docente:** Mansilla Muñoz York Elías  
**Estudiante:** Luca Di Guglielmo  
**Año:** 2026

## Descripción

Este repositorio contiene la resolución de la **Opción B** de la Actividad 10: un script en Python que simula la aplicación de la **Ley 15.678** de la Provincia de Buenos Aires, referida al uso de teléfonos celulares y dispositivos digitales en el aula.

El programa traduce la normativa a una estructura condicional `if / elif / else`:

- Si el docente autorizó el uso con fines pedagógicos, se permite el acceso.
- Si no hay autorización, pero existe una emergencia familiar validada por preceptoría o dirección, la comunicación se canaliza institucionalmente.
- En todos los demás casos, se aplica la restricción general: el celular permanece guardado en la mochila.

> En esta entrega se desarrolla únicamente la **Opción B (script en Python)**. No se incluye el diagrama de flujo de la Opción A.

## Estructura del repositorio

```
actividad-10-lpr/
├── docs/
│   └── InformeEEST1_LPR2026_ACT10_Ley_LucaDiGuglielmo.pdf
├── src/
│   └── ley_celulares.py
├── capturas/
│   └── captura_ejecucion_PENDIENTE.txt
├── .gitattributes
├── .gitignore
├── LICENSE
└── README.md
```

La carpeta `capturas/` contiene un archivo temporal con las instrucciones para reemplazarlo por `captura_ejecucion.png` después de ejecutar el script.

## Requisitos

- Python 3.10 o superior.
- No se utilizan bibliotecas externas.

## Ejecución

Desde la raíz del repositorio:

```bash
python src/ley_celulares.py
```

Salida esperada con los valores por defecto (`False` / `False`):

```
==================================================
=== SISTEMA DE ASESORAMIENTO NORMATIVO ESCOLAR ===
==================================================

Estado de Autorización Docente : False
Estado de Emergencia Validada : False

[RESTRICCIÓN LEY 15.678] Tu celular debe permanecer guardado en la mochila.
==================================================
```

Para probar los otros caminos del algoritmo, se modifican las constantes `AUTORIZACION_DOCENTE` y `EMERGENCIA_FAMILIAR` al comienzo de `src/ley_celulares.py`.

| Autorización docente | Emergencia validada | Resultado |
| :---: | :---: | --- |
| `True` | `True` | Acceso permitido con fines pedagógicos |
| `True` | `False` | Acceso permitido con fines pedagógicos |
| `False` | `True` | Canalización institucional |
| `False` | `False` | Restricción de la Ley 15.678 |

## Informe

El informe académico se encuentra en:

```
docs/InformeEEST1_LPR2026_ACT10_Ley_LucaDiGuglielmo.pdf
```

Fue elaborado siguiendo las normas APA séptima edición. El PDF fue generado con texto real, no como una imagen, por lo que puede editarse en Google Docs.

### Edición en Google Docs

1. Subir el archivo PDF a Google Drive.
2. Hacer clic derecho sobre el archivo y elegir **Abrir con > Google Docs**.
3. Guardar una copia como documento de Google para conservar el formato editable.

También se puede usar **Archivo > Abrir > Subir** desde Google Docs y seleccionar el PDF. La conversión conserva el texto, los títulos, la tabla y las referencias.

## Captura de ejecución

Antes de la entrega final:

1. Ejecutar el script.
2. Tomar una captura de pantalla completa de la terminal.
3. Guardarla como `capturas/captura_ejecucion.png`.
4. Eliminar `capturas/captura_ejecucion_PENDIENTE.txt`.

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consultar el archivo [LICENSE](LICENSE).
