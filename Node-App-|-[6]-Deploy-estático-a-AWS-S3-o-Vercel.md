## Tema: Deploy Estático en AWS S3

#### Versión: 1.0

Por **Luciano Davico** (lldavico@uc.cl)

**Video deployment S3**: [aquí](https://drive.google.com/file/d/1ipLYhNfIKP-FVt4m3dZDgnlPWvvxhCN1/view?usp=sharing)

**Video deployment Vercel**: [aquí](https://drive.google.com/file/d/1AvA89LWVO4ItJvYeWgFSxrlpu_-3iCn3/view?usp=sharing)

#### Objetivo

El objetivo de esta cápsula es mostrar una forma de desplegar los archivos estáticos de sus aplicaciones, ya sean archivos HTML, CSS o JS, en un servidor que esté corriendo en la nube, con una URL asignada. De esta manera, cualquier usuario puede acceder al frontend de su aplicación remotamente y utilizar esta. En esta cápsula se hará uso de *S3*, el cual es un servicio de AWS de almacenamiento en la nube, y alternativamente, *Vercel*, la cual es una plataforma para servir contenido estático.

#### Registro de cuenta gratuita en AWS Console

Para registrarse con una cuenta gratuita en AWS deben seguir el siguiente [link](https://aws.amazon.com/es/free/?all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc). 

* Presionar el botón **Cree una cuenta gratuita**.
* Rellenar formulario simple con contraseña, email y nombre de usuario para la nueva cuenta, luego ingresar los datos.
* En **Información de contacto** deben seleccionar el tipo de cuenta **Personal**, junto al nombre completo, número de teléfono, País/Región (seleccionar Chile), entre otros datos. Luego, aceptar los términos y condiciones y presionar **Crear cuenta y continuar**.
* En la sección **Información de pago** deben ingresar datos de facturación. Es importante notar que AWS sólo les cobrará en caso de que excedan los límites de la capa gratuita de su cuenta. Para esta información pueden utilizar **Match** u otra tarjeta según deseen.
* Una vez ingresados los datos, deberán **confirmar su identidad** mediante llamada de voz o mensaje de texto.
* Finalmente, deben seleccionar el **Plan Basic**, el cual es **gratuito**.
* Realizados todos los pasos anteriores, deben esperar a que AWS active su cuenta, por lo cual recibirán un correo electrónico.
* Listo! ya tienen una cuenta en AWS y podrán empezar a consumir sus servicios. **Importante**: para iniciar sesión en la consola deben ingresar como **usuario raíz**, entregando sus credenciales (email y contraseña).

#### Video

Los pasos a seguir para servir sus archivos estáticos en S3 se encuentran en el siguiente [video](https://drive.google.com/file/d/1ipLYhNfIKP-FVt4m3dZDgnlPWvvxhCN1/view?usp=sharing). La URL para comenzar con S3 está [acá](https://s3.console.aws.amazon.com/s3/).

#### Otra alternativa: Vercel

Si prefieren no perder mucho tiempo aprendiendo a utilizar AWS S3 y buscan una alternativa más rápida, pueden utilizar la plataforma [Vercel](https://vercel.com/). Así, pueden integrar sus archivos de Frontend en su repositorio de Github directamente con la plataforma. A continuación, un [video](https://drive.google.com/file/d/1AvA89LWVO4ItJvYeWgFSxrlpu_-3iCn3/view?usp=sharing) con las indicaciones de cómo realizar el proceso.

#### Links recomendados

* Pasos para crearse una cuenta: https://aws.amazon.com/es/premiumsupport/knowledge-center/create-and-activate-aws-account/
* Creación de cuenta gratuita (*Free tier*): https://aws.amazon.com/es/free/?all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc
* Panel de S3: https://s3.console.aws.amazon.com/s3/
* Reglas de redireccionamiento S3: https://docs.aws.amazon.com/es_es/AmazonS3/latest/dev/how-to-page-redirect.html
* Ejemplos de políticas de bucket: https://docs.aws.amazon.com/es_es/AmazonS3/latest/dev/example-bucket-policies.html
* Crearse una cuenta en Vercel: https://vercel.com/signup
* Documentación de Vercel-CLI: https://vercel.com/docs/cli
* Más información para deployar en Vercel: https://vercel.com/docs