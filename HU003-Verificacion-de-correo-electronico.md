## Historia de usuario detallada

| Identificador           | HU003                          | 
|-------------------------|--------------------------------| 
| Nombre                  | Verificación de correo electrónico | 
| Descripción             | Como usuario registrado, quiero verificar mi correo electrónico mediante un enlace para confirmar mi cuenta. | 
| Criterios de aceptación | 1. El sistema debe enviar un correo electrónico con un enlace de verificación al usuario tras su registro. | 
|                         | 2. El enlace debe caducar después de 24 horas. |
|                         | 3. El sistema debe notificar al usuario si el enlace ha expirado y ofrecer reenviar un nuevo enlace. |
|                         | 4. Si el correo electrónico no está registrado, se debe mostrar un mensaje de error. |
|                         | 5. Al hacer clic en el enlace de verificación, el sistema debe validar la cuenta del usuario y permitir el acceso a todas las funcionalidades. |
|                         | 6. El sistema debe informar al usuario sobre el éxito de la verificación. |
| Mockups                 | ![Mockup de Verificación de Correo](https://github.com/user-attachments/assets/2a6f9459-c8a4-4253-be50-f148d5711a62) ![](https://github.com/CamiloToroUCC/Historias-de-usuario-y-maquetas-del-proyecto-final-UCC./blob/main/Mokups/Frame%203.png?raw=true)
| Autor                   | @CamiloToroUCC                 | 

### Revisión

| Criterio      | Comentario                                | Realizado por    |
|---------------|-------------------------------------------|------------------|
| Completo      | La historia está completa, abordando todos los escenarios de verificación de correo electrónico. | Helen Alejandra |
| Consistente   | Consistente con el flujo estándar de verificación por correo en sistemas de registro. | Helen Alejandra |
| Negociable    | No es negociable ya que la verificación de correo es necesaria para la seguridad de la plataforma. | Helen Alejandra |
| Valiosa       | Asegura que los usuarios sean válidos y activos, mejorando la calidad de la comunidad. | Helen Alejandra |
| Estimable     | La historia es clara y su estimación es fácil, ya que sigue un patrón común de verificación. | Helen Alejandra |
| Pequeña       | La historia tiene un tamaño adecuado para su implementación en un sprint. | Helen Alejandra |
| Comprobable   | Se puede comprobar mediante pruebas de envío y verificación del enlace de correo. | Helen Alejandra |

[Anterior: HU002 - Registro mediante redes sociales](HU002-Registro-mediante-redes-sociales) | [Siguiente: HU004 - Autenticación segura](HU004-Autenticacion-segura)
