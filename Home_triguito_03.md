Saltar al contenido principal
Pitón 
Acceso
Python en Visual Studio Code: versión de marzo de 2021
Avatar
Luciana

16 de marzo de 2021

Nos complace anunciar que el  M arco  2 021 lanzamiento de la extensión de Python para código de Visual Studio ya está disponible. Puede   descargar la extensión de Python desde Marketplace o instalarla directamente desde la galería de extensiones en Visual Studio Code. Si ya tiene instalada la extensión de Python, también puede obtener la última actualización reiniciando Visual Studio Code. Puede obtener más información sobre la   compatibilidad con Python en Visual Studio Code   en la documentación.    

Esta versión se centró en gran medida en la corrección de errores y el trabajo de estabilización en nuestras extensiones de Python, Pylance y Jupyter, e  incluye  una vista previa del soporte mejorado del servidor de lenguaje Jedi para nuestros Python Insiders.  

Si está interesado, se puede comprobar la  lista completa de mejoras i n  nuestra  changelog . 

Una vista previa del soporte mejorado del  servidor de idiomas  Jedi  
¡ Ahora tenemos más soporte de lenguaje robusto y eficiente  para usuarios de servidores de lenguaje Jedi en el programa Insiders de la extensión Python!   

Nuestro equipo ha estado trabajando arduamente para unificar la forma en  que los servidores de idiomas se comunican con la extensión Python . Como  resultado,  hemos  actualizado Jedi para cumplir con el  Protocolo de servidor de idiomas (LSP) . Junto a un mejor desempeño  de funciones como c ompletions  y  fuera de la caja de informe de errores , T su  también  la actualización simplifica  la extensión de Python por  la eliminación de  la necesidad  de instalar  pylint ,  ctags  y cuerda.  



Si desea probar esto, puede unirse a nuestro programa Insiders abriendo la paleta de comandos (Ver> Paleta de comandos…) y ejecutar "Python: Cambiar al canal semanal de Insiders". Una vez que la compilación de información privilegiada termine de  descargarse , se le pedirá que vuelva a cargar la ventana. Si no ha establecido un valor para la configuración del servidor de idioma, entonces estará usando el nuevo servidor de idioma Jedi. De lo contrario ,  puede establecer la configuración de " python.languageServer " en " JediLSP ". 

Esperamos poder llevar esta experiencia a la versión estable de la extensión de Python, por lo que si prueba esto y ve algún problema, envíe un  informe de error .  

Este emocionante cambio aprovecha una  implementación existente  de Jedi detrás de un servidor de idiomas, por lo que nos gustaría agradecer a  Samuel  Roeca  y  David Halter  por ser excelentes socios en esta iniciativa. 

Otros cambios y mejoras 
También hemos agregado pequeñas mejoras y problemas solucionados solicitados por los usuarios que deberían mejorar su experiencia al trabajar con Python en Visual Studio Code. Algunos cambios notables incluyen: 

Añadir  python.tensorBoard.logDirectory configuración  de directorio de registro omitir pronta al iniciar  TensorBoard  sesión de s ( # 15476 )   
La extensión Python ahora se activa cuando se encuentran los siguientes archivos:  Pipfile ,  setup.py ,  requirements.txt ,  manage.py ,  app.py.  (gracias  Dhaval Soneji ) ( # 4765 ) 
Agregue la configuración  debugpyPath . (gracias  djplt ) ( # 14631 ) 
Fijar  Mypy  linter que apunta a la columna número equivocado. (gracias  anttipessa ,  haalto ,  JeonCD  y  junskU ) ( # 14978 )
Nos 're constantemente  prueba A / B ing  nuevas características. Si ve algo diferente que no fue anunciado por el equipo, ¡puede ser parte del experimento! Para ver si forma parte de un experimento, puede comprobar las primeras líneas en el canal de salida de la extensión de Python. Si desea darse de baja  de  las pruebas A / B, puede abrir el usuario  settings.json  archivo ( Ver  >  Comando paleta ...  y ejecutar  Preferencias: Open Settings (JSON) ) y establecer el “ python.experiments.enabled ajuste” a  falso .    

Asegúrese de   descargar la extensión Python   para Visual Studio Code ahora para probar las mejoras anteriores. Si tiene algún problema  o tiene sugerencias ,  presente un problema en la     página de GitHub de Python VS Code . 

AvatarLuciana de Melo e Abud
Administrador de programas, extensión Python en Visual Studio Code

Seguir
  

Publicado en
Pitón
Código de Visual Studio
Leer siguiente
Python en Visual Studio Code: versión de febrero de 2021
Nos complace anunciar que la versión de febrero de 2021 de la extensión de Python para Visual Studio Code ya está disponible. Esta versión incluye la integración de TensorBoard y mejoras en la legibilidad de la cadena de documentos y la navegación del código con Pylance. ¡Sigue leyendo para aprender mas!
Jeffrey Mew Jeffrey Mew 17 de febrero de 2021
9 comentarios
Python en Visual Studio Code: versión de enero de 2021
Nos complace anunciar que la versión de enero de 2021 de la extensión Python para Visual Studio Code ya está disponible. Esta fue una versión breve en la que cerramos un total de 13 problemas e incluye un visor de datos durante la depuración y compatibilidad con PYTHONPATH con Pylance.
Avatar Luciana Abud 21 de enero de 2021
1 comentario
1 comentario
Inicie sesión para unirse a la discusión.

Khalil Nohri
Khalil Nohri
17 de marzo de 2021 13:30
colapsar este comentario copia este enlace de comentario
¿Cuál es la forma de obtener bibliotecas numPy o Pandas en código VS? , ¿o cómo instalar estas bibliotecas de Python en código VS?
 Inicia sesión para responder
Enlaces relevantes
Recursos de Python en Microsoft

Python en Visual Studio

Python en VS Code

Azure Notebooks

Python en Azure

Microsoft en PyPI

Blogueros principales
Avatar
Gerente de Programa Luciana Abud

Claudia Regio
Gerente de Programa Claudia Regio

Savannah Ostrowski
Directora del programa Savannah Ostrowski
II

Jeffrey Mew
Jeffrey Mew
Gerente de programas

judej
judej Gerente
Principal de Ingeniería de Software

Archivo
Marzo 2021
Febrero 2021
Enero de 2021
Diciembre de 2020
Noviembre de 2020
Octubre de 2020
Septiembre de 2020
Agosto de 2020
Julio de 2020
Junio ​​de 2020
Mayo de 2020
Abril de 2020
Marzo de 2020
Febrero de 2020
Enero de 2020
Noviembre de 2019
Octubre de 2019
Septiembre de 2019
Agosto de 2019
Junio ​​de 2019
Mayo de 2019
Abril de 2019
Marzo de 2019
Febrero de 2019
Enero de 2019
Diciembre de 2018
Noviembre de 2018
Octubre de 2018
Septiembre de 2018
Agosto de 2018
Julio de 2018
Junio ​​de 2018
Mayo de 2018
Abril de 2018
Marzo de 2018
Febrero de 2018
Diciembre de 2017
Noviembre de 2017
Septiembre de 2017
Agosto de 2017
Junio ​​de 2017
Mayo de 2017
Abril de 2017
Marzo de 2017
Febrero de 2017
Diciembre de 2016
Noviembre de 2016
Octubre de 2016
Septiembre de 2016
Agosto de 2016
Junio ​​de 2016
Mayo de 2016
Abril de 2016
Marzo de 2016
Febrero de 2016
Mantente informado
What's new
Surface Duo
Surface Laptop Go
Surface Pro X
Surface Go 2
Surface Book 3
Microsoft 365
Windows 10 apps
HoloLens 2
Microsoft Store
Account profile
Download Center
Microsoft Store support
Returns
Order tracking
Virtual workshops and training
Microsoft Store Promise
Financing
Education
Microsoft in education
Office for students
Office 365 for schools
Deals for students & parents
Microsoft Azure in education
Enterprise
Azure
AppSource
Automotive
Government
Healthcare
Manufacturing
Financial services
Retail
Developer
Microsoft Visual Studio
Windows Dev Center
Developer Center
Microsoft developer program
Channel 9
Microsoft 365 Dev Center
Microsoft 365 Developer Program
Microsoft Garage
Company
Careers
About Microsoft
Company news
Privacy at Microsoft
Investors
Diversity and inclusion
Accessibility
Security
English (United States)
SitemapContact MicrosoftPrivacyTerms of useTrademarksSeguridad y ecoAcerca de nuestros anuncios© Microsoft 2021
