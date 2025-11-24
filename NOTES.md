# SoftHSM2 & OpenSC (pkcs11-tool)

## Kurulum ve Ayarlar
[SoftHSM2](https://github.com/disig/SoftHSM2-for-Windows/releases/download/v2.5.0/SoftHSM2-2.5.0-portable.zip) indir

[OpenSC](https://github.com/OpenSC/OpenSC/releases/tag/0.26.1)

[OpenSC - pkcs11-tool dokümantasyon](https://htmlpreview.github.io/?https://github.com/OpenSC/OpenSC/blob/master/doc/tools/tools.html#pkcs11-tool)

[Youtube videosunda](https://www.youtube.com/watch?v=zTt9wp5vXDE&list=PLgBMtP0_D_aec5yMhAmcjmeFoJGwfgLKy) `softhsm2` ve onun üzerinde işlem yapmak için `pkcs11-tool` kurulumu hakkında güzel bilgi var.

Aşağıdaki  env variable'lar ayarlanmalı
```powershell
$env:SOFTHSM2_CONF="E:\apps\SoftHSM2\etc\softhsm2.conf"
$env:SOFTHSM2_LIB_64="E:\apps\SoftHSM2\lib\softhsm2-x64.dll"
$env:PATH="$($env:PATH);C:\Program Files\OpenSC Project\OpenSC\tools;E:\apps\SoftHSM2\bin;E:\apps\SoftHSM2\lib"
$env:OPENSSL_CONF = "E:\sandbox\xades\tools\openssl_pkcs11.conf"
```

`softhsm2.conf` içerisinde `token`'ların -kriptografik işlem birimleri- nerede tutulacağını ayarlayabilirsin
```ini
directories.tokendir = E:\apps\SoftHSM2\tokens\
```

## Komutlar

Token initialize etme
```powershell
# SoftHsm üzerinde token initialize etme
> softhsm2-util --init-token --slot 0 --label "my_slot"

# pkcs11-tool ile SoftHsm modülü ile public/private key oluşturmak. Keyler hsm içinde oluyor.
> pkcs11-tool --module $env:SOFTHSM2_LIB_64 `
    --login --slot 1696330871 `
    --keypairgen --key-type RSA:2048 `
    --id 01 `
    --label mykey

# Hsm üzerindeki private key'leri listelemek    
> pkcs11-tool --module $env:SOFTHSM2_LIB_64  --login --list-objects --type privkey

# Hsm'in içerisindeki keyler için openssl ile sertifika üretmek    
> openssl req `
    -new `
    -engine pkcs11 `
    -keyform engine `
    -key "pkcs11:model=SoftHSM%20v2;manufacturer=SoftHSM%20project;serial=3ab2ec89e51bf477;token=my_slot;id=%01;object=mykey;type=private" `
    -out .\tools\new.req `
    -subj "/C=TR/ST=Istanbul/L=Istanbul/O=MyOrg/OU=Test/CN=my_slot"

# Csr ile yeni bir sertifika oluşturmak
> openssl x509 `
    -req `
    -engine pkcs11 `
    -keyform engine `
    -in ./tools/new.req `
    -signkey "pkcs11:token=my_slot;object=mykey;type=private" `
    -days 365 `
    -out ./tools/new-cert.pem

# sertifikayı hsm üzerine yüklemek için DER formatına dönüştürme
> openssl x509 `
    -in ./tools/new-cert.pem `
    -outform DER `
    -out ./tools/new-cert.der

# sertifikayı hsm üzerine yükleme
> pkcs11-tool --module $env:SOFTHSM2_LIB_64 `
  --slot 1696330871 `
  --login `
  --write-object ./tools/new-cert.der `
  --type cert `
  --id 01 `
  --label "my-cert"

# Sertifikları listeleme
> pkcs11-tool --module $env:SOFTHSM2_LIB_64 `
  --slot 1696330871 `
  --login `
  --list-objects --type cert
  ```

  ## Mersel Java İmzalama Tool'u

  Hsm ile çalışmak için set edilmesi gereken `env`'ler
  ```powershell
  $env:PKCS11_LIBRARY="E:\\apps\\SoftHSM2\\lib\\softhsm2-x64.dll"
  $env:PKCS11_SLOT=1696330871
  $env:CERTIFICATE_PIN=1234
  ```