### Flujo de Trabajo


Se llega a la determinación de usar Gitflow como flujo de trabajo, a continuación  encontrarán mas detalle del flujo

## Git flow 

![image](https://user-images.githubusercontent.com/98784975/196059669-1d036224-b80a-494a-adf3-19ffecd320c2.png)


## Ramas

|Nombre rama|Propósito|
|-----------|---------|
|Master / Main | Esta rama contiene el paquete de funcionalidades entregadas al cliente.|
|Release | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.|
| Desarrollo |	En esta rama se integran los cambios desarrollados en cada feature.|
| Features	| Cada rama feature contiene la implementación de una funcionalidad o historia de usuario.

## Acuerdos del flujo de trabajo

|Acción |Quién	|Cuándo	|Dónde| 
|-----|---------|-------|------
|Clonar el repositorio central|	El equipo de desarrolladores |	Al iniciar el proyecto|	A la maquina local de cada desarrollador|
|Desde la rama Develop se saca la rama Feature, el nombre de la rama debe ser "Feature"/"nombre HU"|	El desarrollador responsable de la HUXXX |	Durante el desarrollo |	En la maquina local de cada desarrollador y en el repositorio remoto|
|Se realiza la codificación en feature de la rama local feature y se hace luego push a la feature remoto |El desarrollador responsable de la HUXXX| Al finalizar el desarrollo de la feature. Verificar que se corrieron y se pasaron todos los tests	En la maquina local de cada desarrollador.
|se hace un Pull Request para pedir aprobacion de Merge con la rama develop desde feature |	El desarrollador responsable de la HUXXX	|Pull Request	| Repositorio remoto |






