productividadPlus


# 1.	Introduccion

## 1.1	Proposito
 
*ProductividadPlus 1.0.0.*<br>
Este documento describe los requisitos para ProductividadPlus, Es una 
plataforma para computador para gestionar tareas y proyectos de la empresa. 
Su propósito es definir una tarea y fecha para que la productividad en los 
empleados suba.

## 1.2 Convenciones del documento

•	Los requisitos funcionales están numerados como *RQ001*-xxx<br>
•	Para las palabras importantes están en negrita <br>
•	Las historias de usuario están numerados como *HS001*-xxx<br>

## 1.3 Convenciones del documento

En esta plataforma llamada *ProductividadPlus*, se busca que el sistema 
ayude a la empresa con los empleados y el rendimiento sea mejor, sobre todo 
llevar un registro más manejable para los gerentes

## 1.4	Alcance del producto

*ProductividadPlus* debe permitir a los usuarios:

•	Seleccionar tarea<br>
•	Decir fecha limite<br>
•	Dar reporte de productividad<br>
•	Actualizaciones del estado de actividad<br>
•	Visualización de progreso<br>
•	Ayudante con IA <br>

## 1.5	Referencias
•	https://monday.com/lang/es<br>
•	https://clickup.com/<br>
•	Acuerdo de Procesamiento de Datos<br>
•	Política de Derechos de Autor<br>
•	Aviso Legal<br>
# 2 Descripción general

## 2.1 perspectiva del producto

*ProductividadPlus* viene a remplazar a las aplicaciones comunes para traer un manejo mejorado de la productividad de los empleados y un registro de cada uno.
![image](https://github.com/user-attachments/assets/eaa7562f-3ced-4b5a-8ffc-d292859b24a1)



## 2.2 Funciones del producto

•	Ingreso de usuario con su rol<br>
•	Cambiar tarea<br>
•	Estadísticas de productividad<br>
•	Fechas de finalización de proyecto <br>
•	Agregar tarea<br>
•	Envió de reportes <br>
•	Chat bot para ayuda al cliente<br>
![image](https://github.com/user-attachments/assets/eaa7562f-3ced-4b5a-8ffc-d292859b24a1)

## 2.3 Clases de usuario y características
| *Clases*    | Funciones o características                |
|-----------|-------------------------------------------|
| *Empleado*| En esta clase puede seleccionar tarea, hacer reporte de|
|           |  productividad y ver sus estadísticas.       |
|   *Gerente* |En esta clase puede añadir tareas, colocar fechas limites y recibir |
|            | reportes de los usuarios.|   
                                                     
## 2.4 Entorno operativo 
•	Linux Ubuntu 24.04 LTS “Noble Numbat”( RAM: 2 GB mínimo, SSD: 20 GB mínimo, Núcleos: 2 núcleos mínimo)

•	Windows 11 (RAM: 4 GB mínimo, SSD: 64 GB mínimo, Núcleos: 2 núcleos mínimo)

•	MacOS 15.4.1 (RAM: 8 GB mínimo, SSD: 50 GB mínimo, Núcleos: 4 núcleos mínimo)

![image](https://github.com/user-attachments/assets/3c22eb69-a45a-4f1d-a0fa-56ff0c12b6a4)
## 2.5 Restricciones de diseño e implementación
* Python

* Django

* SQL lite

## 2.6 Documentación de usuario
### 1)  Requisitos mínimos para acceso web:<br>
•	Navegador actualizado: Chrome, Firefox, Safari o Edge.<br>
•	Conexión a Internet estable (mínimo 5 Mbps recomendados).<br>
•	Dispositivo compatible: PC o laptop con Linux, Windows 11 o macOS 15.4.1.<br>
### 2) Acceso a la plataforma:<br>
•	Ingresar a la URL oficial de ProductividadPlus.<br>
•	Escribir usuario y contraseña en el formulario de inicio de sesión.<br>
•	Pulsar el botón "Iniciar sesión".<br>
###   3) Funciones para empleados:<br>
•	Seleccionar una tarea desde el panel de tareas disponibles.<br>
•	Reportar el avance diario desde la sección "Reportar productividad".<br>
•	Visualizar estadísticas de su propio desempeño en "Mi progreso".<br>
### 4)  Funciones para gerentes:<br>
•	Agregar nuevas tareas desde el menú "Administrar tareas".<br>
•	Asignar tareas a empleados y establecer fechas límite.<br>
•	Recibir reportes automáticos de los empleados en la sección "Reportes".<br>
•	Ver estadísticas de productividad global y de cada usuario.<br>	
### 5)  Función del asistente IA:<br>
•	Sugerir tareas prioritarias automáticamente.<br>
•	Recomendar asignaciones basadas en rendimiento anterior de los empleados.<br>
### 6)  Actualizaciones de estado:<br>
•	Cambiar el estado de una tarea (Pendiente, En progreso, Finalizada).<br>
•	Los empleados deben actualizar el estado de su tarea diariamente.<br>
### 7)  Cerrar sesión:<br>
•	Hacer clic en el ícono de perfil en la esquina superior derecha.<br>
•	Seleccionar la opción "Cerrar sesión" para salir de la plataforma.<br>

## 2.7 Suposiciones y dependencias
*Supuestos:* <br>
•	Un inicio de sesión<br>
•	Una interface interactiva<br>
•	Una página responsiva<br>
•	Una base de datos para los reportes<br>
•	Un rol administrativo (gerente)<br>
	*Dependencia:*<br>
•	Una API para que el chat de ayuda funcione <br>
•	Una base de datos estable <br>
# 3 Restricciones de diseño e implementación:
## 3.1 Suposiciones y dependencias
se utilizará una paleta de colores elegantes y sobrios, adecuada para un formato interactivo de carácter formal. Esta elección busca reforzar el tono académico y profesional del proyecto. <br>
![image](https://github.com/user-attachments/assets/618efad9-9f56-4fd5-9ee0-c6b50c27af99)
## 3.2 Interfaces de hardware
El hardware que vamos a manejar es: <br>
•teclado: Este se usara para agregar información sobre el usuario, realizar reportes, buscar en la pagina y ingreso de usuario<br>
•mouse: para seleccionar botones y entrar a otras partes <br>
•impresora: para poder hacer un reporte físico y poder tener la información a la mano <br>
•pantalla: en esta se visualizara toda la plataforma<br>
## 3.3 Interfaces de software
Software está conectado a una base de datos SQL lite de los empleados, una API de ayuda al cliente y gerente.<br>
•      SQLite : SQLite es un motor de base de datos SQL embebido, autocontenido, sin servidor y transaccional<br>
•	SMTP: Protocolo para enviar correos electrónicos entre servidores<br>
•	API de Gmail: Este se usara para enviar los Gmail del gerente o del empleado entre si<br>

## 3.4 Interfaces de Comunicación
•	HTTPS: Protocolo seguro para navegar por internet. Cifra la información entre tu navegador y el sitio web. <br>
•	SMTP: Protocolo para enviar correos electrónicos entre servidores<br> 
•	APIs: Interfaz que permite que dos programas se comuniquen y compartan funciones o datos.<br>
•	OpenVPN: Protocolo VPN que crea una conexión segura y cifrada entre tu dispositivo y una red. <br>
•	IKEv2/IPsec: Protocolo VPN rápido y estable, ideal para móviles. Protege la conexión con cifrado.<br>
# 4 Restricciones de diseño e implementación:
##  4.1 empleado agregue proyecto 
|     id       |    Nombre       |
|------------|-----------------|
|      [*HS008*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/8#issue-3027095986)      |     Asignación de tareas            |

##  4.2 Establecer fecha de entrega 
|     id       |    Nombre       |
|------------|-----------------|
|      [*HS003*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/3#issue-3027089821)      |     Modificación de fecha            |
|      [*HS009*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/9#issue-3027097039)      |     establecimiento de fecha        |

##  4.3 Dar actualizaciones de actividad 

|     id       |    Nombre       |
|------------|-----------------|
|      [*HS005*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/5#issue-3027091868)      |     Actualizaciones de actividad            |
|      [*HS010*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/10#issue-3027098554)      |    actualización del estado de actividad           |
|      [*HS013*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/13#issue-3027101974)      |     Visualización del progreso           |
|      [*HS014*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/14#issue-3027103225)      |        cambio de estado de tarea        |

##  4.4 reporte productividad 
|     id       |    Nombre       |
|------------|-----------------|
|      [*HS006*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/6#issue-3027093132)      |     usuario del reporte            |
|      [*HS011*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/11#issue-3027099309)      |     reporte de productividad           |

##  4.5 Ingreso de usuario

|     id       |    Nombre       |
|------------|-----------------|
|      [*HS001*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/1#issue-3027086199)      |     Recuperación de contraseña         |
|      [*HS012*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/12#issue-3027100540)      |     inicio de sesión           |

##  4.6 Visualización del estado 
|     id       |    Nombre       |
|------------|-----------------|
|      [*HS007*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/7#issue-3027094056)      |     visualizacion de tareas          |
|      [*HS013*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/13#issue-3027101974)      |     visualizacion de estadisticas       |

##  4.7 ayudante chat bot
|     id       |    Nombre       |
|------------|-----------------|
|      [*HS015*](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-4/issues/15#issue-3027118015)      |     asistente IA            |

# 5 Requisitos No Funcionales
## 5.1 objetivos de negocio
###  ARS Reducidos de ProductividadPlus

| Actor            | Requisito                                            | Satisfactor                                 |
|------------------|------------------------------------------------------|----------------------------------------------|
| Empleado         | Reportar productividad                               | Módulo “Reportar productividad”              |
| Empleado         | Ver estadísticas personales                          | Módulo “Mi progreso”                         |
| Gerente          | Asignar tareas y establecer fechas límite            | Función de asignación de tareas              |
| Gerente          | Visualizar estadísticas globales y por usuario       | Módulo de estadísticas                       |
| Usuario general  | Iniciar sesión seguro                                | HTTPS + formulario de inicio de sesión       |
| Usuario general  | Recuperar contraseña                                  | Función de recuperación de acceso            |
| Equipo técnico   | Modificar módulo de reportes sin afectar otros       | Diseño modular del sistema                   |
| Cliente externo  | Acceder al historial de pedidos de forma segura      | Sistema web + HTTPS                          |
| Administrador    | Integrar nueva sede sin reconfiguración compleja     | Infraestructura adaptable                    |
| Plataforma       | Cumplir con normativa de protección de datos (GDPR)  | Gestión de datos segura + Políticas legales  |
### Objetivo de negocio 1

| *Descripción del objetivo*         | Incrementar la productividad de los empleados mediante la gestión digital de tareas |
|--------------------------------------|--------------------------------------------------------------------------------------|
| *Tiempo de cumplimiento*           | 6 meses desde la implementación                                                      |
| *Mejora esperada al negocio*       | Mayor eficiencia laboral y reducción de tiempos improductivos                        |

---

### Objetivo de negocio 2

| *Descripción del objetivo*         | Disminuir el tiempo de reporte y control de actividades en un 30%                    |
|--------------------------------------|--------------------------------------------------------------------------------------|
| *Tiempo de cumplimiento*           | 1 año, anualmente                                                                    |
| *Mejora esperada al negocio*       | Optimización en la toma de decisiones gerenciales gracias a reportes automáticos     |

---

### Objetivo de negocio 3

| *Descripción del objetivo*         | Aumentar el cumplimiento de fechas límite en los proyectos                           |
|--------------------------------------|--------------------------------------------------------------------------------------|
| *Tiempo de cumplimiento*           | 1 año                                                                                |
| *Mejora esperada al negocio*       | Mejora en la reputación empresarial y entrega puntual de productos o servicios       |

---

### Objetivo de negocio 4

| *Descripción del objetivo*         | Integrar un asistente de IA que automatice recomendaciones de tareas                 |
|--------------------------------------|--------------------------------------------------------------------------------------|
| *Tiempo de cumplimiento*           | 8 meses                                                                              |
| *Mejora esperada al negocio*       | Reducción en la carga de planificación manual y mejora en la asignación de recursos  |

---

### Objetivo de negocio 5

| *Descripción del objetivo*         | Consolidar una base de datos de productividad y desempeño individual de empleados    |
|--------------------------------------|--------------------------------------------------------------------------------------|
| *Tiempo de cumplimiento*           | 1 año                                                                                |
| *Mejora esperada al negocio*       | Análisis de desempeño más preciso para políticas de incentivos y desarrollo profesional |

## 5.2 Restricciones de Negocio

### Restricción de negocio 1

| *Descripción de la restricción*           | El sistema debe entrar en operación en menos de un año                        |
|---------------------------------------------|------------------------------------------------------------------------------|
| *Usuario que expresa esta restricción*     | Junta directiva internacional                                                |
| *Justificación para esta restricción*      | Se podría perder el 30% de los clientes de no hacerlo antes de un año       |

---

### Restricción de negocio 2

| *Descripción de la restricción*           | El sistema debe estar disponible en plataformas web y móviles desde el inicio |
|---------------------------------------------|--------------------------------------------------------------------------------|
| *Usuario que expresa esta restricción*     | Dirección de operaciones                                                       |
| *Justificación para esta restricción*      | La mayoría de los usuarios accede desde dispositivos móviles                   |

---

### Restricción de negocio 3

| *Descripción de la restricción*           | No se debe superar el presupuesto aprobado de desarrollo                       |
|---------------------------------------------|--------------------------------------------------------------------------------|
| *Usuario que expresa esta restricción*     | Gerencia financiera                                                            |
| *Justificación para esta restricción*      | Existe una limitación presupuestaria definida por el consejo directivo         |

---

### Restricción de negocio 4

| *Descripción de la restricción*           | Debe cumplir con normativas de protección de datos (como GDPR o similares)     |
|---------------------------------------------|--------------------------------------------------------------------------------|
| *Usuario que expresa esta restricción*     | Área jurídica y de cumplimiento                                                |
| *Justificación para esta restricción*      | Evitar sanciones legales y garantizar la confianza del cliente                 |

## 5.3 Restricciones Tecnológicas

###  Rendimiento

| Restricción                                        | Descripción                                                                 |
|---------------------------------------------------|-----------------------------------------------------------------------------|
| Tiempo de respuesta                               | El sistema debe responder rápidamente a la selección de tareas y envío de reportes del usuario (≤ 1 segundo). |
| Tiempo de carga                                   | Las páginas principales deben cargar en menos de 1 segundo con buena conexión. |
| Capacidad de concurrencia                         | Soportar al menos 100 usuarios simultáneos sin degradación perceptible.    |
| Uso de recursos                                    | El consumo de memoria y CPU debe mantenerse regulado. El ancho de banda no debe superar los 60 Mbps durante pruebas de carga. |

---

###  Seguridad

| Restricción                     | Descripción                                                                 |
|--------------------------------|-----------------------------------------------------------------------------|
| Autenticación                  | El sistema requiere ID y contraseña entregados por la empresa para el ingreso. |
| Autorización                   | Control de acceso basado en roles (empleado, gerente) consultados desde la base de datos. |
| Encriptación                   | Cifrado de contraseñas con bcrypt; uso obligatorio de HTTPS para las conexiones. |
| Protección ante ataques        | Medidas contra fuerza bruta, inyección SQL, malware; uso de reCAPTCHA tras 4 intentos fallidos. |

---

###  Privacidad y Protección de Datos

| Restricción                      | Descripción                                                                 |
|----------------------------------|-----------------------------------------------------------------------------|
| Cumplimiento legal               | Alineado con la Ley de Protección de Datos Personales (Habeas Data - Colombia). |
| Consentimiento informado         | El usuario debe aceptar términos y condiciones para el uso de sus datos.   |
| Almacenamiento seguro            | Datos cifrados y accesibles solo por personal autorizado con alto cargo.   |
| Anonimización                    | Los datos sensibles no serán vinculados directamente al usuario.           |

---

### Atributos de Calidad del Software

| Atributo       | Descripción                                                                 |
|----------------|-----------------------------------------------------------------------------|
| Usabilidad     | Interfaz intuitiva, clara y accesible para empleados y gerentes.            |
| Confiabilidad  | Alta disponibilidad: el sistema debe estar operativo el 99.9% del tiempo.   |
| Mantenibilidad | Código estructurado y modular para facilitar el mantenimiento.              |
| Portabilidad   | Compatible con Windows 11, Linux y macOS 15.4.1.                            |
| Escalabilidad  | Capaz de crecer en funcionalidades y mejorar la interfaz sin reestructuración mayor. |

## 5.4 escenarios de calidad
 ###  Escenario de Calidad 1 

| *ID*   | EC001                          |
|----------|--------------------------------|
| *Fuente* | Vendedor                     |
| *Estímulo* | La opción de consultar existencia |
| *Artefacto* | Sistema                   |
| *Ambiente* | En operación normal        |
| *Respuesta* | Se valida la existencia del producto antes de realizar la venta |
| *Medida de la respuesta* | Menos de 2 segundos |

 ###  Escenario de Calidad 2

| *ID*   | EC002                          |
|----------|--------------------------------|
| *Fuente* | Administrador               |
| *Estímulo* | Incremento de usuarios simultáneos |
| *Artefacto* | Servidor de aplicaciones |
| *Ambiente* | Operación normal          |
| *Respuesta* | El sistema maneja la carga sin disminuir rendimiento |
| *Medida de la respuesta* | Hasta 500 usuarios simultáneos (>95% eficiencia) |

 ###  Escenario de Calidad 3

| *ID*   | EC003                          |
|----------|--------------------------------|
| *Fuente* | Administrador               |
| *Estímulo* | Agregar nueva sede con 200 usuarios |
| *Artefacto* | Infraestructura          |
| *Ambiente* | Operación continua        |
| *Respuesta* | El sistema permite integración sin reconfiguración significativa |
| *Medida de la respuesta* | Integración en menos de 2 horas |

 ###  Escenario de Calidad 4

| *ID*   | EC004                          |
|----------|--------------------------------|
| *Fuente* | Cliente                     |
| *Estímulo* | Accede al historial de pedidos |
| *Artefacto* | Sistema web              |
| *Ambiente* | Operación diaria          |
| *Respuesta* | El historial se carga completo |
| *Medida de la respuesta* | Menos de 3 segundos |

 ###  Escenario de Calidad 5

| *ID*   | EC005                          |
|----------|--------------------------------|
| *Fuente* | Supervisor                  |
| *Estímulo* | Solicita generación de reporte mensual |
| *Artefacto* | Módulo de reportes       |
| *Ambiente* | Normal con carga          |
| *Respuesta* | Reporte generado en pantalla |
| *Medida de la respuesta* | Máximo 5 segundos |

 ###  Escenario de Calidad 6

| *ID*   | EC006                          |
|----------|--------------------------------|
| *Fuente* | Equipo de desarrollo        |
| *Estímulo* | Realiza cambio en módulo de reportes |
| *Artefacto* | Código del sistema        |
| *Ambiente* | En ambiente de pruebas     |
| *Respuesta* | El cambio se aplica sin afectar otros módulos |
| *Medida de la respuesta* | No se generan errores en pruebas automatizadas |

 ###  Escenario de Calidad 7

| *ID*   | EC007                          |
|----------|--------------------------------|
| *Fuente* | Usuario sin privilegios     |
| *Estímulo* | Intenta acceder a datos confidenciales |
| *Artefacto* | Sistema                   |
| *Ambiente* | Operación normal          |
| *Respuesta* | Acceso bloqueado y notificado |
| *Medida de la respuesta* | Acceso denegado, notificación inmediata |

 ###  Escenario de Calidad 8

| *ID*   | EC008                          |
|----------|--------------------------------|
| *Fuente* | Hacker externo              |
| *Estímulo* | Intenta interceptar contraseñas |
| *Artefacto* | Base de datos            |
| *Ambiente* | Ataque en curso           |
| *Respuesta* | Contraseñas cifradas no son legibles |
| *Medida de la respuesta* | SHA-256 implementado, sin vulnerabilidad |

 ###  Escenario de Calidad 9

| *ID*   | EC009                          |
|----------|--------------------------------|
| *Fuente* | Usuario                     |
| *Estímulo* | Accede durante horario laboral |
| *Artefacto* | Servidor                 |
| *Ambiente* | Operación continua        |
| *Respuesta* | Sistema responde correctamente |
| *Medida de la respuesta* | 99.9% de disponibilidad mensual |

 ###  Escenario de Calidad 10

| *ID*   | EC010                          |
|----------|--------------------------------|
| *Fuente* | Sistema                     |
| *Estímulo* | Falla inesperada del servidor principal |
| *Artefacto* | Infraestructura          |
| *Ambiente* | Producción                |
| *Respuesta* | Sistema entra en modo respaldo automáticamente |
| *Medida de la respuesta* | Recuperación < 1 minuto, sin pérdida de datos |

![image](https://github.com/user-attachments/assets/654c43f0-7374-4f2b-b2db-00737300a509)




# 6. Otros Requisitos
*Cumplimiento legal adicional: El sistema debe cumplir la Ley 1581 de 2012 de Colombia sobre protección de datos.

*Multilenguaje: La aplicación debe estar disponible en español e inglés.

*sesiones abiertas solo en un dispositivo para evitar ataques 

## A. Glosario
aquí esta la definición de cada termino utilizado en ese formato:
 

## B. Modelos de análisis   
*Diagrama de flujo:*

![image](https://github.com/user-attachments/assets/f5b80122-0e99-4b8c-85f8-23b974270482)

*Diagrama de clases:*

![image](https://github.com/user-attachments/assets/2ac64a29-2dc7-4fcc-8ef9-40773d5fabad)

*Diagrama de servidores:*

![image](https://github.com/user-attachments/assets/26f16fe7-bbfa-4565-9ae6-9a15ffe12584)
