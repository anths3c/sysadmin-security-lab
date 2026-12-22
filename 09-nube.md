# 09 · Microsoft Entra ID y Microsoft 365

[Desarrollo del bloque en 7 lecciones](temas/09/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](08-permisos.md)

Una nueva empleada puede entrar en el portal de la empresa pero no encuentra su correo.

## Conceptos

Microsoft Entra ID, antes Azure AD, gestiona identidades y acceso a aplicaciones en la nube. AD DS ofrece servicios de dominio tradicionales. Una organización puede usar ambos y sincronizar identidades. Tener el mismo nombre de usuario en dos servicios no demuestra cómo están integrados.

Microsoft 365 agrupa servicios como Exchange Online para correo, Teams para colaboración, OneDrive para archivos de trabajo individuales y SharePoint para recursos compartidos. Una licencia habilita servicios según el plan. Los permisos determinan a qué recursos concretos se accede.

En un alta se comprueba la solicitud aprobada, la identidad, los grupos, la licencia, los métodos de autenticación y el acceso esperado. La autenticación multifactor combina factores distintos, por ejemplo una contraseña y un dispositivo registrado.

## Ejercicio

Preparar una ficha ficticia para recepción con aplicaciones, licencia requerida, grupos, responsable de autorización y prueba final. No hace falta una suscripción.

## Pregunta de repaso

Si inicia sesión pero no aparece el buzón, ¿qué revisar?

<details><summary>Ver respuesta razonada</summary>

Comprobar el servicio de correo incluido y activado, el aprovisionamiento del buzón, el estado del servicio y si funciona el acceso web antes de tocar el perfil local.

</details>

[Continuar →](10-powershell.md)
