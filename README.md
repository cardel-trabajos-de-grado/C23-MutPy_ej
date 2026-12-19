# MutPy_ej

Un ejemplo más complejo del uso de MutPy-Pynguin: pruebas de mutación sobre funciones que consultan una base de datos MySQL.

| | |
|---|---|
| Trabajo de grado | Detección de vulnerabilidades de la configuración de seguridad en aplicaciones Flask mediante el uso de pruebas de mutación |
| Autores | Harold Andrés Montaño Hurtado y Juan Steban Veloza Guevara |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2025 |
| Repositorios del trabajo | [cors_cfg_security](https://github.com/cardel-trabajos-de-grado/C23-cors_cfg_security) (generador de mutantes), [Prueba2](https://github.com/cardel-trabajos-de-grado/C23-Prueba2) (caso de estudio que cita el documento), [DemoTG](https://github.com/cardel-trabajos-de-grado/C23-DemoTG) (aplicación Flask con base de datos), [EJ_FlaskAPP](https://github.com/cardel-trabajos-de-grado/C23-EJ_FlaskAPP) (ejemplo de Flask), [MutPy_ej](https://github.com/cardel-trabajos-de-grado/C23-MutPy_ej) y [MutPy_SimpleTests](https://github.com/cardel-trabajos-de-grado/C23-MutPy_SimpleTests) (ejemplos con MutPy), [Pdf_TG](https://github.com/cardel-trabajos-de-grado/C23-Pdf_TG) (comparación de metodologías) |
| Repositorio original | [HaroldMontanoHurtado/MutPy_ej](https://github.com/HaroldMontanoHurtado/MutPy_ej) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C23-configuracion-web/ |

## De qué trata

El trabajo aplica pruebas de mutación a la configuración de seguridad de aplicaciones Flask. En este ejercicio, de 2024, los autores ensayaron la herramienta MutPy con código corriente. Después la descartaron, según el documento, por su incompatibilidad con muchas dependencias de Python y Flask, y programaron sus propios operadores con el módulo `ast`. MutPy_SimpleTests trae el caso mínimo. Este repositorio agrega una base de datos, pruebas que dependen de ella y un reporte HTML ya generado.

## Cómo funciona

`calls.py` tiene tres funciones: `isEmpl` dice si un nombre es de un empleado, `isCustomer` si es de un cliente y `cantVent` devuelve cuántas ventas hizo un empleado. Las consultas están en `db/consultas.py`, y `main.py` ofrece un menú de consola para cargar y revisar datos.

La carpeta `example/` contiene un segundo caso sin base de datos, con un conjunto de pruebas más completo (`simple_good_test.py`) y otro más débil (`simple_week_test.py`).

## Tecnologías

Python, unittest, MutPy, Flask, flask_mysqldb y MySQL.

## Estructura del repositorio

```
calls.py, simple_eg.py   código que se prueba
test/                    pruebas de calls.py y simple_eg.py
db/                      conexión y consultas
main.py                  menú de consola
example/                 ejemplo sin base de datos y sus pruebas
reports/                 reporte HTML de MutPy
```

## Cómo ejecutarlo

Los pasos salen del código y de las notas del autor, y no se volvieron a probar.

Se necesita MySQL con la base `ejmutpy` y las tablas `empleados`, `clientes` y `ventas`. El repositorio no trae el script, y los datos de conexión se ajustan en `db/connection.py`. El autor trabajó con un clon editable de MutPy, llamado `mutpy-pynguin-flask-mut`, que instaló desde su carpeta con `pip3 install -e .` para poder modificar la herramienta mientras la usaba.

```bash
# pruebas unitarias
python3 -m unittest -v test/test_crud.py
python3 -m unittest -v test/test_simple.py

# mutación sobre calls.py
mut.py --target calls.py --unit-test test/test_crud.py -m -c
mut.py --target calls.py --unit-test test/test_crud.py -m -c -e
mut.py --target calls.py --unit-test test/test_crud.py -m --report reports/report_01.txt
mut.py --target calls.py --unit-test test/test_crud.py -m -c --report-html reports

# mutación sobre el ejemplo sin base de datos
mut.py --target example/simple.py --unit-test example/test/simple_good_test.py -m -c
mut.py --target example/simple.py --unit-test example/test/simple_week_test.py -m -c
mut.py --target example/short.py --unit-test example/test/simple_short_test.py -m -c
```

| Opción | Significado |
|---|---|
| `--target`, `-t` | Archivo que se va a mutar |
| `--unit-test`, `-u` | Archivo con las pruebas unitarias |
| `-m` | Muestra el código de cada mutante |
| `-c` | Colorea la salida |
| `-e` | Agrega los operadores experimentales, que generan más mutantes |
| `--report` | Guarda el reporte en un archivo |
| `--report-html` | Guarda el reporte HTML en la carpeta indicada |

### Cómo leer el resumen

| Campo | Significado |
|---|---|
| `Mutation score` | Porcentaje de mutantes detectados, sin contar los incompetentes. El tiempo va entre corchetes |
| `all` | Total de mutantes generados |
| `killed` | Mutantes que hicieron fallar alguna prueba |
| `survived` | Mutantes que pasaron todas las pruebas |
| `incompetent` | Mutantes que no se pudieron ejecutar por un error |
| `timeout` | Mutantes que excedieron el tiempo límite |

El autor anotó como ejemplo una corrida con 114 mutantes: 6 detectados, 108 incompetentes y ninguno sobreviviente. El puntaje fue del 100 %, calculado sobre seis mutantes.

## Resultados

El reporte guardado en `reports/index.html`, del 28 de abril de 2024, corresponde a `calls.py` con las tres pruebas de `test_crud`. De 12 mutantes, 5 fueron detectados, 2 sobrevivieron y 5 resultaron incompetentes, para un puntaje del 71,4 %.

## Limitaciones

Las pruebas de `test_crud.py` esperan datos concretos en la base, por ejemplo un empleado llamado Juan con diez ventas. Sin esos registros fallan.

## Licencia

El repositorio no declara licencia.
