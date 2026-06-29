# Laboratorio 5 - Multimedia, Audio, Login y Notificaciones

**Alumno:** Fabrisio Aliaga
**Código:** 22200003

## Descripción
En este laboratorio, se extendió la aplicación DemoData para interactuar con el hardware del dispositivo. 
Se implementó la captura de fotos y videos usando `FileProvider`, grabación de audio con `MediaRecorder`, programación 
de notificaciones persistentes con `WorkManager`, y un sistema de inicio de sesión (Login Gate). 
Finalmente, se unificó todo el historial (incluyendo el GPS del Lab 4) en una sola lista polimórfica en la pantalla de perfil.

## Capturas de Pantalla en la Tablet
<img width="1600" height="960" alt="imagen05" src="https://github.com/user-attachments/assets/3bffedc9-3cec-4c96-8506-68f967e3dd9a" />
<img width="1600" height="960" alt="imagen04" src="https://github.com/user-attachments/assets/7c9ce60c-5e95-4414-8a8a-512aa5b9c4cb" />
<img width="1600" height="960" alt="imagen03" src="https://github.com/user-attachments/assets/53f9cd68-1175-4bfa-8bb7-c9b57c92b0fa" />
<img width="1600" height="960" alt="imagen02" src="https://github.com/user-attachments/assets/7784d043-3789-4983-9e93-f545d120f4d7" />
<img width="1600" height="960" alt="imagen01" src="https://github.com/user-attachments/assets/99309531-f970-4125-bcf9-3b626238f302" />
<img width="1600" height="960" alt="imagen09" src="https://github.com/user-attachments/assets/64c1e4f7-da5d-4bde-9da8-d3b64164ca4d" />
<img width="1600" height="960" alt="imagen08" src="https://github.com/user-attachments/assets/7d23bb4d-a825-4aaa-b177-f62b5c485a6d" />
<img width="1600" height="960" alt="imagen07" src="https://github.com/user-attachments/assets/a4100f70-5967-4779-ab90-06da68e75dd1" />
<img width="1600" height="960" alt="imagen06" src="https://github.com/user-attachments/assets/753096c2-384e-4ee2-9232-c36fc57b2ef1" />


## Ejercicios Propuestos Completados
- [ ] **Ejercicio 1:** Mostrar miniaturas de video en la lista usando Coil.
- [x] **Ejercicio 2:** Agregar un contador visual del nivel de volumen al grabar audio usando `MediaRecorder.getMaxAmplitude()`.
- [ ] **Ejercicio 3:** Botón para cancelar la notificación programada usando `WorkManager.getInstance(context).cancelWorkById(uuid)`.
- [ ] **Ejercicio 4:** Botón para exportar todo el historial unificado a un archivo CSV.
- [ ] **Ejercicio 5:** Validar credenciales de forma segura usando PBKDF2 (`PasswordHasher`) en lugar de comparar textos planos.
