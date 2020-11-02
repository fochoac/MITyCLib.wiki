### compile

Lista de dependencias de compilación para el proyecto. Estas dependencias son necesarias para compilar y ejecutar la aplicación:

| GroupId             | ArtifactId                                                   | Versión | Tipo | License                                                      | Opcional |
| :------------------ | :----------------------------------------------------------- | :------ | :--- | :----------------------------------------------------------- | :------- |
| commons-lang        | [commons-lang](http://commons.apache.org/lang/) | 2.4     | jar  | [The Apache Software License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0.txt) | No       |
| commons-logging     | [commons-logging](http://commons.apache.org/logging) | 1.1.1   | jar  | [The Apache Software License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0.txt) | No       |
| es.mityc.jumbo.adsi | [MITyCLibAPI](../blob/master/MITyCLibAPI/src/main/resources/META-INF/Licenses/EUPL%20v.1.1.pdf) | No       |
| es.mityc.jumbo.adsi | [MITyCLibTSA](../blob/master/MITyCLibTSA/src/main/resources/META-INF/Licenses/EUPL%20v.1.1.pdf) | No       |
| es.mityc.jumbo.adsi | xmlsec-1.4.2-ADSI                                            | 1.1     | jar  | -                                                            | No       |
| es.mityc.jumbo.adsi | [MITyCLibOCSP](../blob/master/MITyCLibOCSP/src/main/resources/META-INF/Licenses/EUPL%20v.1.1.pdf) | Si       |



### runtime

Lista de dependencias en tiempo de ejecución para el proyecto. Estas dependencias son necesarias para ejecutar la aplicación:

| GroupId | ArtifactId                                                   | Versión | Tipo | License                                                      |
| :------ | :----------------------------------------------------------- | :------ | :--- | :----------------------------------------------------------- |
| xalan   | [xalan](http://xml.apache.org/xalan-j/) | 2.7.1   | jar  | [The Apache Software License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0.txt) |



### test

Lista de dependencias de pruebas del proyecto. Estas dependencias sólo son necesarias para compilar y ejecutar las pruebas de la aplicación:

| GroupId             | ArtifactId                                                   | Versión | Tipo | License                                                      | Opcional |
| :------------------ | :----------------------------------------------------------- | :------ | :--- | :----------------------------------------------------------- | :------- |
| es.mityc.jumbo.adsi | [MITyCLibCert](../blob/master/MITyCLibCert/src/main/resources/META-INF/Licenses/EUPL%20v.1.1.pdf) | Si       |
| es.mityc.jumbo.adsi | [MITyCLibTrust](../blob/master/MITyCLibTrust/src/main/resources/META-INF/Licenses/EUPL%20v.1.1.pdf) | Si       |
| junit               | [junit](http://junit.org/) | 4.3.1   | jar  | [Common Public License Version 1.0](http://www.opensource.org/licenses/cpl1.0.txt) | Si       |
| log4j               | [log4j](http://logging.apache.org/log4j/docs/) | 1.2.14  | jar  | [The Apache Software License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0.txt) | Si       |



## Dependencias Transitivas del Proyecto

Esta es una lista de dependencias transitvas para el proyecto. Las dependencias transitivas son dependencieas de las dependencias del proyecto.



### compile

Lista de dependencias de compilación para el proyecto. Estas dependencias son necesarias para compilar y ejecutar la aplicación:

| GroupId            | ArtifactId                                                   | Versión | Tipo | License                                                      |
| :----------------- | :----------------------------------------------------------- | :------ | :--- | :----------------------------------------------------------- |
| commons-codec      | commons-codec                                                | 1.2     | jar  | -                                                            |
| commons-httpclient | [commons-httpclient](http://jakarta.apache.org/commons/httpclient/) | 3.0.1   | jar  | [Apache License](http://www.apache.org/licenses/LICENSE-2.0) |
| org.bouncycastle   | [bcmail-jdk16](http://www.bouncycastle.org/java.html) | 1.45    | jar  | [Bouncy Castle Licence](http://www.bouncycastle.org/licence.html) |
| org.bouncycastle   | [bcprov-jdk16](http://www.bouncycastle.org/java.html) | 1.45    | jar  | [Bouncy Castle Licence](http://www.bouncycastle.org/licence.html) |
| org.bouncycastle   | [bctsp-jdk16](http://www.bouncycastle.org/java.html) | 1.45    | jar  | [Bouncy Castle Licence](http://www.bouncycastle.org/licence.html) |



### runtime

Lista de dependencias en tiempo de ejecución para el proyecto. Estas dependencias son necesarias para ejecutar la aplicación:

| GroupId  | ArtifactId                                                   | Versión | Tipo | License                                                      |
| :------- | :----------------------------------------------------------- | :------ | :--- | :----------------------------------------------------------- |
| xalan    | [serializer](http://xml.apache.org/xalan-j/) | 2.7.1   | jar  | [The Apache Software License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0.txt) |
| xml-apis | [xml-apis](http://xml.apache.org/commons/components/external/) | 1.3.04  | jar  | [The Apache Software License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0.txt) |



### test

Lista de dependencias de pruebas del proyecto. Estas dependencias sólo son necesarias para compilar y ejecutar las pruebas de la aplicación:

| GroupId             | ArtifactId                                                   | Versión | Tipo | License                                                      |
| :------------------ | :----------------------------------------------------------- | :------ | :--- | :----------------------------------------------------------- |
| es.gob              | DNIeJCAProvider                                              | 1.4     | jar  | -                                                            |
| es.mityc.jumbo.adsi | [MITyCLibCrypt](../blob/master/MITyCLibCrypt/src/main/resources/META-INF/Licenses/EUPL%20v.1.1.pdf) |
| es.mityc.jumbo.adsi | iaikPkcs11Wrapper                                            | 1.1.7   | jar  | -                                                            |
| org.mozilla         | jss                                                          | 4.2.5   | jar  | -                                                            |
| sun.security.pkcs11 | sunpkcs11                                                    | 1.0     | jar  | -                                                            |



## Gráfico de Dependencias


### Árbol de dependencias

- es.mityc.jumbo.adsi:MITyCLibXADES:jar:1.1.7
  - es.mityc.jumbo.adsi:MITyCLibTSA:jar:1.1.7 (compile)
    - commons-httpclient:commons-httpclient:jar:3.0.1 (compile) 
      - commons-codec:commons-codec:jar:1.2 (compile) 
  - es.mityc.jumbo.adsi:MITyCLibAPI:jar:1.1.7 (compile) 
    - org.bouncycastle:bcprov-jdk16:jar:1.45 (compile) 
    - org.bouncycastle:bcmail-jdk16:jar:1.45 (compile) 
    - org.bouncycastle:bctsp-jdk16:jar:1.45 (compile) 
  - commons-logging:commons-logging:jar:1.1.1 (compile) 
  - commons-lang:commons-lang:jar:2.4 (compile) 
  - es.mityc.jumbo.adsi:xmlsec-1.4.2-ADSI:jar:1.1 (compile) 
  - xalan:xalan:jar:2.7.1 (runtime)
    - xalan:serializer:jar:2.7.1 (runtime)
      - xml-apis:xml-apis:jar:1.3.04 (runtime) 
  - junit:junit:jar:4.3.1 (test) 
  - es.mityc.jumbo.adsi:MITyCLibCert:jar:1.1.7 (test)
    - es.mityc.jumbo.adsi:iaikPkcs11Wrapper:jar:1.1.7 (test) 
    - es.gob:DNIeJCAProvider:jar:1.4 (test) 
    - org.mozilla:jss:jar:4.2.5 (test) 
    - sun.security.pkcs11:sunpkcs11:jar:1.0 (test) 
  - log4j:log4j:jar:1.2.14 (test) 
  - es.mityc.jumbo.adsi:MITyCLibTrust:jar:1.1.7 (test)
    - es.mityc.jumbo.adsi:MITyCLibCrypt:jar:1.1.7 (test) 
  - es.mityc.jumbo.adsi:MITyCLibOCSP:jar:1.1.7 (compile) 



## Licencias

**Desconocida:** Codec, Unnamed - es.gob:DNIeJCAProvider:jar:1.4, Unnamed - es.mityc.jumbo.adsi:iaikpkcs11wrapper:jar:1.1.7, Unnamed - es.mityc.jumbo.adsi:xmlsec-1.4.2-ADSI:jar:1.1, Unnamed - org.mozilla:jss:jar:4.2.5, Unnamed - sun.security.pkcs11:sunpkcs11:jar:1.0

**Apache License:** HttpClient

**EUPL:** MITyCLibAPI, MITyCLibCert, MITyCLibCrypt, MITyCLibOCSP, MITyCLibTSA, MITyCLibTrust, MITyCLibXADES

**Bouncy Castle Licence:** Bouncy Castle CMS and S/MIME API, Bouncy Castle OpenPGP API, Bouncy Castle Provider

**Common Public License Version 1.0:** JUnit

**The Apache Software License, Version 2.0:** Commons Lang, Commons Logging, Log4j, XML Commons External Components XML APIs, Xalan Java, Xalan Java Serializer



## Detalles del Fichero

| Fichero                      | Tamaño           | Entries        | Clases         | Packages    | JDK Rev | Debug      | Sealed  |
| :--------------------------- | :--------------- | :------------- | :------------- | :---------- | :------ | :--------- | :------ |
| commons-codec-1.2.jar        | 29,38 kb         | 30             | 19             | 5           | 1.1     | debug      | -       |
| commons-httpclient-3.0.1.jar | 273,22 kb        | 162            | 148            | 8           | 1.1     | debug      | -       |
| commons-lang-2.4.jar         | 255,67 kb        | 148            | 127            | 9           | 1.2     | debug      | -       |
| commons-logging-1.1.1.jar    | 59,26 kb         | 42             | 28             | 2           | 1.1     | debug      | -       |
| DNIeJCAProvider-1.4.jar      | 255,70 kb        | 173            | 158            | 23          | 1.6     | release    | sealed  |
| MITyCLibAPI-1.1.7.jar        | 166,48 kb        | 140            | 102            | 13          | 1.6     | debug      | -       |
| MITyCLibTSA-1.1.7.jar        | 68,44 kb         | 27             | 7              | 1           | 1.6     | debug      | -       |
| xmlsec-1.4.2-ADSI-1.1.jar    | 606,78 kb        | 412            | 342            | 31          | 1.6     | debug      | -       |
| xalan-2.7.1.jar              | 3,03 Mb          | 1.577          | 1.513          | 49          | 1.1     | debug      | -       |
| MITyCLibCert-1.1.7.jar       | 3,99 Mb          | 217            | 132            | 12          | 1.6     | debug      | -       |
| MITyCLibOCSP-1.1.7.jar       | 95,26 kb         | 52             | 22             | 4           | 1.6     | debug      | -       |
| MITyCLibTrust-1.1.7.jar      | 110,88 kb        | 77             | 16             | 1           | 1.6     | debug      | -       |
| junit-4.3.1.jar              | 104,05 kb        | 118            | 99             | 12          | 1.5     | debug      | -       |
| log4j-1.2.14.jar             | 358,83 kb        | 288            | 256            | 19          | 1.1     | debug      | -       |
| Total                        | Tamaño           | Entries        | Clases         | Packages    | JDK Rev | Debug      | Sealed  |
| 14                           | 9,35 Mb          | 3.463          | 2.969          | 189         | 1.6     | 13         | 1       |
| compile: 8                   | compile: 1,52 Mb | compile: 1.013 | compile: 795   | compile: 73 | -       | compile: 8 | -       |
| test: 5                      | test: 4,80 Mb    | test: 873      | test: 661      | test: 67    | -       | test: 4    | test: 1 |
| runtime: 1                   | runtime: 3,03 Mb | runtime: 1.577 | runtime: 1.513 | runtime: 49 | -       | runtime: 1 | -       |