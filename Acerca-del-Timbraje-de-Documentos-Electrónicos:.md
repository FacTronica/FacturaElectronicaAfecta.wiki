**Como es el proceso de timbraje de documentos electrónicos en SII Chile ?**
<br>El timbraje de documentos electrónicos se realiza directamente en el sitio del sii, en donde se debe autenticar con certificado digital. El timbraje es un archivo xml que contiene la información del timbraje realizado, como por ejemplo, fecha de autorización, folio desde, folios hasta, etc...

**Como es el archivo de timbraje que entrega el SII ?**
<br>El sii entrega un archivo xml con la información del timbraje en el siguiente formato.
`<?xml version="1.0"?>`
`<AUTORIZACION>`
`<CAF version="1.0">`
`<DA>`
`<RE>11111111-1</RE>`
`<RS>DISTRIBUIDORA Y COMERCIAL NNNNN SPA</RS>`
`<TD>33</TD>`
`<RNG><D>500</D><H>1090</H></RNG>`
`<FA>2018-09-12</FA>`
`<RSAPK><M>rAHSf1bzAIOSJDAISJDIVmuQA6WMxfQ==</M><E>Aw==</E></RSAPK>`
`<IDK>300</IDK>`
`</DA>`
`<FRMA algoritmo="SHA1withRSA">MhZndSwJMT1fyASDISAIDJOAISDIOASIONASDIAOE5c/mGjQQCeBHPA==</FRMA>`
`</CAF>`
`<RSASK>-----BEGIN RSA PRIVATE KEY-----`
`MIIBOgIBAAJBAKwB0n9W85TWNZa7QcNOyVTPS/kPnYemJhenyVxDrezLW+dDQxTS`
`B+BxAP/5bFcCIQCJsh0se5ltYDhkQwNoj802jHNVWidTTXue/x8UB8tn/wIhAJQ9`
`DGm427GKJ9nr98oFIXu5MpKg6R92ndf3UurC0VRc`
`-----END RSA PRIVATE KEY-----`
`</RSASK>`
`<RSAPUBK>-----BEGIN PUBLIC KEY-----`
`MFowDQYJKoZIhvcNAASIJDIASOJDIOKwB0n9W85TWNZa7QcNOyVTPS/kPnYem`
`JhenyVxASDOIASAOSIJDIAOSJDRpW/juF7r4E1xElZrkAOljMX0CAQM=`
`-----END PUBLIC KEY-----`
`</RSAPUBK>`
`</AUTORIZACION>`

**Como se aplica el timbraje de documentos electrónicos con el SDK Factronica ?**
<br>En el txt se deben enviar las variables que componen el timbraje de folios autorizado por el SII Chile.
