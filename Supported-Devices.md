Below is a list of devices/applications we have tested the client with. Please update the list with your own devices.

### Certificate Requirements

* `Basic256Sha256` requires a SHA256 signature, e.g. `openssl x509 -req -sha256 ...`. By default, `openssl` creates only a SHA1 signature.

### Kepware v6

#### Authentication

- Anonymous
- Username

Security Policy | Security Mode
--------------- | -------------
None | None
Basic128Rsa15 | Sign
Basic128Rsa15 | SignAndEncrypt
Basic256 | Sign
Basic256 | SignAndEncrypt


### Ignition 8 (Eclipse Milo)

#### Authentication

- Anonymous
- Username

Security Policy | Security Mode
--------------- | -------------
None | None           
Basic128Rsa15 | SignAndEncrypt 
Basic256 | SignAndEncrypt 
Basic256Sha256 | SignAndEncrypt 
Aes128_Sha256_RsaOaep | SignAndEncrypt 
Aes256_Sha256_RsaPss | SignAndEncrypt 

### OPC UA ANSI C Demo Server v1.8.3
https://www.unified-automation.com/downloads/opc-ua-servers/file/download/details/opc-ua-ansi-c-demo-server-v183-windows.html

#### Authentication

- Anonymous

Security Policy | Security Mode
--------------- | -------------
Basic256Sha256 | Sign 
Basic256Sha256 | SignAndEncrypt 
Aes128_Sha256_RsaOaep | Sign
Aes128_Sha256_RsaOaep | SignAndEncrypt 
Aes256_Sha256_RsaPss | Sign
Aes256_Sha256_RsaPss | SignAndEncrypt 

### Prosys Simulation Server

### Authentication

- Anonymous
- Username
- Certificate

Security Policy | Security Mode
--------------- | -------------
None | None
Basic128Rsa15 | Sign 
Basic128Rsa15 | SignAndEncrypt 
Basic256 | Sign 
Basic256 | SignAndEncrypt 
Basic256Sha256 | Sign 
Basic256Sha256 | SignAndEncrypt 

### Siemens SIMATIC S7-1500 PLC

#### Authentication

- Anonymous

Security Policy | Security Mode | Status
--------------- | ------------- | ------
None | None | OK
Basic128Rsa15 | Sign | OK
Basic128Rsa15 | SignAndEncrypt | OK
Basic256 | Sign | OK
Basic256 | SignAndEncrypt | OK
Basic256Sha256 | Sign | OK
Basic256Sha256 | SignAndEncrypt | OK

### Phoenix Contact PLCNext

#### Authentication

- Username

Security Policy | Security Mode | Status
--------------- | ------------- | ------
Basic256 | Sign | OK
Basic256 | SignAndEncrypt | OK
Basic256Sha256 | Sign | OK
Basic256Sha256 | SignAndEncrypt | OK