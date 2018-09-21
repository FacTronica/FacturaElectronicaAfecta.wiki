**En que variable del txt se define el Folio al documento electrónico a emitir ?**
<br>El folio lo debe asignar el sistema de gestión y enviarlo en la variable $IdDoc["Folio"]="12345";

**Que dato se debe asignar en la variable $Emisor["GiroEmis"]="NNNN"; ?**
<br>En esta variable se debe definir el o los giros comerciales del contribuyente, información que es proporcionada por el SII. Además en el sistema de gestión o erp debe existir un mantenedor para configurar el giro de la empresa.

**Que dato se debe asignar en la variable $Emisor["Acteco"]="NNNN"; ?** 
<br>En esta variable se define el código de la actividad económica del contribuyente, información que es proporcionada por el SII. Además en el sistema de gestión o erp debe existir un mantenedor para configurar el código de actividad económica de la empresa.