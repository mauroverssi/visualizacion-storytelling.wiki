## Introducción

Está es la documentación del dashboard [Encuesta de Salarios](https://datastudio.google.com/reporting/a3485d72-7210-4f8a-bb28-1139438dae13), desarrollado con las respuestas del formulario [Ask A Manager Salary Survey 2021](https://www.askamanager.org/2021/04/how-much-money-do-you-make-4.html) descargadas el 10/02/2022 desde este [este enlace](https://docs.google.com/spreadsheets/d/1IPS5dBSGtwYVbjsfbaMCYIWnOuRmJcbequohNxCyGVw/edit?resourcekey#gid=1625408792).

La información fue descargada como un archivo .csv y procesada utilizando el paquete estadístico R versión 1.41717.

## Variables de la base de datos original 

La base de datos utilizada para el analísis y el dashboard está constituida de 27.750 observaciones y 17 variables. 

### Descripción de la variables

|| Variable | Tipo |Descripción |
|--- | --- | --- |--- |
|1.|How old are you?| Texto |Edades de los participantes agrupados por 6 rangos de edad|
|2.| Industry  | Texto |Industria en la que trabaja el encuestado |
|3.| Job title  | Texto |Nombre del puesto de trabajo |
|4.| Additional context on job title  | Texto |Contexto adicional sobre el puesto de trabajo|
|5.| Annual salary | Número |Salario anual|
|6.| Other monetary comp| Número |Compensaciones adicionales al salario|
|7.| Currency| Texto|Moneda en la que gana el salario|
|8.| Currency - other| Texto|Otra moneda en la que gana el salario|
|9.| Additional context on income| Texto|Contexto adicional sobre los ingresos|
|10.| Country| Texto|País dónde trabaja|
|11.| State| Texto|Estado de los Estados Unidos dónde trabaja si es trabajador de ese país|
|12.| City| Texto|Ciudad dónde trabaja|
|13.| Overall years of professional experience| Texto|Años de experiencia en trabajo profesional|
|14.| Overall years of professional experience| Texto|Años de experiencia en el campo de trabajo|
|15.| Highest level of education completed| Texto|Grado educativo más alto completado|
|16.| Gender| Texto|Género|
|17.| Race| Texto|Raza|

## Variables luego de modeladas

Luego de modeladas la base de datos resultante está formada por 27.750 observaciones y 21 variables

|| Variable | Tipo |Descripción |
|--- | --- | --- |--- |
|1.|edad| Texto |Edades de los participantes agrupados por 6 rangos de edad|
|2.| industria | Texto |Industria en la que trabaja el encuestado |
|3.| titulo  | Texto |Nombre del puesto de trabajo |
|4.| contexto_adicional | Texto |Contexto adicional sobre el puesto de trabajo|
|5.| salario_anual | Número |Salario anual|
|6.| otros_ingresos| Número |Compensaciones adicionales al salario|
|7.| moneda| Texto|Moneda en la que gana el salario|
|8.| otra_moneda| Texto|Otra moneda en la que gana el salario|
|9.| informacion_adicional_ingresos| Texto|Contexto adicional sobre los ingresos|
|10.| anos_experiencia_profesional| Texto|Años de experiencia en trabajo profesional|
|11.| anos_experiencia_campo | Texto|Años de experiencia en el campo de trabajo|
|12.| nivel_educativo | Texto|Grado educativo más alto completado|
|13.| genero| Texto|Género|
|14.| raza| Texto|Raza|
|15.| país| Texto|País dónde trabaja|
|16.| estado| Texto|Estado de los Estados Unidos dónde trabaja si es trabajador de ese país|
|17.| ciudad| Texto|Ciudad dónde trabaja|
|18.| tipo_cambio| Número|Tipo de cambio a pesos colombianos de la moneda en la fecha del analísis|
|19.| salario_anual_c| Texto|Salario anual en pesos colombianos resultado de multiplicar el salario anual por el tipo de cambio|
|20.| compensaciones_c| Texto|Compensaciones adicionales al salario en pesos colombianos resultado de multiplicar las compensaciones por el tipo de cambio|
|21.| ingreso_total_c  | Número|Ingreso total en pesos colombianos resultado de sumar salario_anual_c y compensaciones_c|

## Procedimiento paso a paso

El siguiente es el procedimiento para replicar el analísis con una base actualizada utilizando R como software para la carga y limpieza

1. Descargar la base actualizada en formato csv. desde [Ask A Manager Salary Survey 2021](https://www.askamanager.org/2021/04/how-much-money-do-you-make-4.html)
2. Cargar y realizar una limpieza preliminar de la base y la variable "Country" utilizando el script [1_carga y limpieza.R](https://github.com/mauroverssi/visualizacion-storytelling/blob/ce3bbaa3620244ad072ce011a8ec71538196e675/dashboard2/1_carga%20y%20limpieza.R)
3. Realizar una limpieza general de la variable estado utilizando el script [2_Limpieza_estado.R](https://github.com/mauroverssi/visualizacion-storytelling/blob/ce3bbaa3620244ad072ce011a8ec71538196e675/dashboard2/2_Limpieza_estado.R)
4. Cargar las funciones contenidas en el script [3_city.R](https://github.com/mauroverssi/visualizacion-storytelling/blob/ce3bbaa3620244ad072ce011a8ec71538196e675/dashboard2/3_city.R) para utilizar places de Google Maps para hacer una limpieza general de las variables país, estado y ciudad. 
5. Utilizar el script [4_Direcciones_limpias.R](https://github.com/mauroverssi/visualizacion-storytelling/blob/bae26422b6cc37272c52be28c75dd18b36f02f70/dashboard2/4_Direcciones_limpias.R) para terminar de limpiar los campos de ciudad, país y estado. 
6. Aplicar este último script [5_Ingresos_a_pesos_colombianos.R](https://github.com/mauroverssi/visualizacion-storytelling/blob/bae26422b6cc37272c52be28c75dd18b36f02f70/dashboard2/5_Ingresos_a_pesos_colombianos.R) para convertir los salarios y compensaciones a pesos colombianos (actualizar los tipos de cambio) y generar la columna de ingresos totales. Además este script creara un archivo final en .csv que se podrá cargar en Google Data Studio y así actualizar el dashboard. 
