**Como se solicita el timbraje de documentos electrónicos en SII Chile ?**
<br>El timbraje de documentos electrónicos se realiza directamente en el sitio del sii, en donde al momento de solicitar el timbraje, el sii entrega un archivo xml que contiene la información con el rango de folios autorizados.

**Como es el archivo de timbraje que entrega el SII ?**
<br>En el siguiente link se puede ver un archivo de ejemplo del formato.
<br>https://github.com/FacTronica/FacturaElectronicaAfecta/blob/master/FoliosSII_ejemplo.xml

**Como se integra el timbraje al sistema de gestión o erp ?**
<br>En el sistema de gestión o erp, se recomienda crear una base de datos para almacenar la información de los timbrajes. Se debe crear una tabla con los campos necesarios para almacenar cada dato del timbraje. 

**Como se Integra el timbraje de documentos electrónicos con el SDK Factronica ?**
<br>En el txt se deben enviar las variables que componen el timbraje de folios autorizado por el SII Chile. Los datos del timbraje deben corresponder al folio asignado a la factura, además se deben enviar en el txt los datos del timbraje que corresponda al folio emitido.

**Como debe quedar en el txt la sección de timbraje ?**
<br>$CAF["RE"]="11111111-1";# RUT EMISOR
<br>$CAF["RS"]="PEREZ PRUEBAS SPA"; # RAZON SOCIAL EMISOR
<br>$CAF["TD"]="33"; # TIPO DE DOCUMENTO
<br>$CAF["RNG_D"]="7184"; # FOLIO DESDE
<br>$CAF["RNG_H"]="7282";# FOLIO HASTA
<br>$CAF["FA"]="2017-06-22";# FECHA AUTORIZACION TIMBRAJE
<br>$CAF["RSAPK_M"]="NNNNNNN"; # MODULO LLAVE PRIVADA TIMBRAJE
<br>$CAF["RSAPK_E"]="Aw=="; # MODULO EXPONENTE TIMBRAJE
<br>$CAF["RSAPK_IDK"]="300"; # INDICE DEL TIMBRAJE
<br>$CAF["FRMA"]="NNNNNNN"; # FIRMA DEL TIMBRAJE
<br>$CAF["RSASK"]="NNNNNN"; # LLAVE PRIVADA DEL TIMBRAJE
<br>$CAF["RSAPUBK"]="NNNNNNNNN"; # LLAVE PUBLICA DEL TIMBRAJE