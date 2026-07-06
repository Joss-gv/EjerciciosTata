PRUEBA DE CARGA DE LOGIN - JMETER

1. Objetivo

Realizar una prueba de carga sobre el servicio de autenticación de Fake Store API utilizando Apache JMeter, parametrizando las credenciales desde un archivo CSV y verificando el cumplimiento de los criterios de desempeño establecidos.

Servicio probado:

POST https://fakestoreapi.com/auth/login

La prueba fue desarrollada utilizando Apache JMeter y emplea un archivo CSV para parametrizar las credenciales de inicio de sesión.

2. Tecnologías utilizadas

- Apache JMeter 5.6.3
- Java JDK 17
- Windows 11
- PowerShell
- Git

3. Estructura del proyecto

jmeter-login-load-test/
│
├── data/
│   └── users.csv
│
├── test-plan/
│   └── login-load-test.jmx
│
├── reports/
│   └── html-report/
│
├── results/
│   └── results.jtl
│
├── readme.txt
└── conclusiones.txt

4. Datos de entrada

-Las credenciales utilizadas durante la prueba se encuentran en:
data/users.csv

-El archivo CSV contiene las siguientes columnas:
user,passwd

-Cada fila representa un usuario que será utilizado durante la ejecución de la prueba.

5. Escenario de prueba

-La prueba ejecuta solicitudes **POST** al servicio de autenticación utilizando las credenciales almacenadas en el archivo CSV.
-El escenario fue configurado para alcanzar al menos **20 transacciones por segundo (TPS).
-Debido a que el **Constant Throughput Timer** de JMeter trabaja con solicitudes por minuto, el rendimiento objetivo se configuró de la siguiente manera:
20 TPS × 60 segundos = 1200 solicitudes por minuto


6. Configuración de la prueba en JMeter

Thread Group

- Número de hilos: 50
- Ramp-Up: 60 segundos
- Loop Count: Forever
- Scheduler: Habilitado
- Duración: 300 segundos

Constant Throughput Timer

- Throughput objetivo: 1200 solicitudes por minuto
- Basado en: Todos los hilos activos

HTTP Request

- Método: POST
- Protocolo: HTTPS
- Servidor: fakestoreapi.com
- Ruta: /auth/login

Encabezado HTTP
Content-Type: application/json

Cuerpo de la solicitud
json
{
  "username": "${user}",
  "password": "${passwd}"
}

7. Validaciones realizadas

Durante la ejecución de la prueba se verifican los siguientes criterios:

- El código de respuesta HTTP debe ser 200.
- El tiempo de respuesta debe ser menor o igual a 1500 ms.
- El porcentaje de errores debe ser inferior al 3 % del total de solicitudes.

8. Ejecución de la prueba

Abrir una consola de PowerShell desde la carpeta raíz del proyecto y ejecutar el siguiente comando:
jmeter -n -t .\test-plan\login-load-test.jmx -l .\results\results.jtl -e -o .\reports\html-report


Si la carpeta del reporte ya existe, eliminarla antes de volver a ejecutar la prueba:
Remove-Item -Recurse -Force .\reports\html-report

Posteriormente, ejecutar nuevamente el comando de JMeter.

9. Revisión del reporte

Una vez finalizada la ejecución, abrir el siguiente archivo en un navegador web:

reports/html-report/index.html

El proyecto incluye:

- Archivo de resultados (.jtl)
- Reporte HTML de JMeter
- Scripts utilizados
- Archivo CSV con datos de entrada

10. Resultados obtenidos

La prueba se ejecutó durante 5 minutos con un objetivo de 20 transacciones por segundo (TPS).

Resultados obtenidos:

---------------------------------------------------------
Métrica                              Resultado
---------------------------------------------------------
Duración de la prueba                5 minutos
Solicitudes totales                  5953
Solicitudes exitosas                 5952
Solicitudes fallidas                 1
Porcentaje de error                  0.0168 % (≈0.02 %)
Tiempo promedio de respuesta         326.17 ms
Mediana                              316 ms
Tiempo mínimo                        301 ms
Tiempo máximo                        1961 ms
Percentil 90                         325 ms
Percentil 95                         356.6 ms
Percentil 99                         533 ms
Throughput                           19.86 TPS (objetivo: 20 TPS)
---------------------------------------------------------

Durante toda la ejecución, el throughput se mantuvo estable alrededor de las 20 transacciones por segundo, cumpliendo el objetivo definido para la prueba.
El porcentaje de errores fue de 0.0168 % (1 solicitud de 5953), muy por debajo del límite máximo permitido del 3 %.
El único error registrado ocurrió porque una solicitud presentó un tiempo de respuesta de 1961 ms, superando el límite establecido de 1500 ms.