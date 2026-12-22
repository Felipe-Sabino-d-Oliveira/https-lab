# Laboratório HTTPS com OpenSSL e Nginx

## 1. Objetivo

Implementar um servidor web Nginx com suporte a HTTPS, utilizando um certificado digital autoassinado gerado com OpenSSL em um container Alpine e executado por meio do Docker Compose.

O laboratório demonstra a configuração de TLS, a utilização de certificados digitais e o redirecionamento automático de HTTP para HTTPS.

## 2. Tecnologias utilizadas

- Docker Desktop
- Docker Compose
- Nginx (Alpine)
- OpenSSL
- Alpine Linux

## 3. Estrutura do projeto

```text
https-lab/
├── docker-compose.yml
├── Dockerfile
├── .gitignore
├── README.md
├── nginx/
│   └── default.conf
├── certs/
│   ├── server.crt
│   └── server.key
└── html/
    └── index.html
```

**Atenção:** o arquivo `server.key` contém a chave privada e não deve ser compartilhado ou publicado.

## 4. Geração do certificado digital

O certificado foi gerado utilizando um container temporário Alpine com OpenSSL:

```powershell
docker run --rm --mount "type=bind,source=$((Get-Location).Path)\certs,target=/certs" alpine:3.22 sh -c 'apk add --no-cache openssl && openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /certs/server.key -out /certs/server.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"'
```

O certificado foi configurado para o endereço `localhost`, com validade de 365 dias.

### Inspeção do certificado

```powershell
docker run --rm --mount "type=bind,source=$((Get-Location).Path)\certs,target=/certs,readonly" alpine:3.22 sh -c 'apk add --no-cache openssl >/dev/null && openssl x509 -in /certs/server.crt -noout -subject -issuer -dates -ext subjectAltName'
```

A inspeção confirmou que o emissor e o titular são iguais (`CN=localhost`), característica de um certificado autoassinado.

## 5. Execução do servidor

Com o Docker Desktop em execução, iniciar o projeto:

```powershell
docker compose up -d --build
```

Verificar o estado do container:

```powershell
docker compose ps
```

Consultar os logs:

```powershell
docker compose logs nginx
```

## 6. Testes realizados

### Teste 1 — Redirecionamento HTTP para HTTPS

```powershell
curl.exe -I http://localhost:8080
```

Resultado esperado:

```text
HTTP/1.1 301 Moved Permanently
Location: https://localhost:4433/
```

O código 301 confirma o redirecionamento permanente para HTTPS.

### Teste 2 — Acesso HTTPS

```powershell
curl.exe -k https://localhost:4433
```

O parâmetro `-k` permite testar a conexão mesmo com o certificado autoassinado.

O servidor retornou o conteúdo HTML da página inicial.

### Teste 3 — Negociação TLS com OpenSSL

```powershell
docker run --rm -it alpine:3.22 sh -c 'apk add --no-cache openssl >/dev/null && openssl s_client -connect host.docker.internal:4433 -servername localhost'
```

O teste confirmou:

- Conexão estabelecida com o servidor.
- Certificado apresentado com `CN=localhost`.
- Negociação do protocolo TLS 1.3.
- Cifra negociada `TLS_AES_256_GCM_SHA384`.
- Código de verificação 18, indicando certificado autoassinado.

O código 18 é esperado neste laboratório e não representa falha na negociação TLS.

## 7. Questões teóricas

### 1. Qual a diferença entre HTTP e HTTPS?

HTTP é um protocolo utilizado para transferir informações entre cliente e servidor sem criptografia na comunicação. HTTPS utiliza TLS para proteger os dados transmitidos, oferecendo confidencialidade e integridade, além de permitir a autenticação do servidor por meio de certificados digitais.

### 2. Qual a função da chave privada e do certificado digital?

A chave privada é utilizada em operações criptográficas que permitem ao servidor comprovar sua identidade e participar do estabelecimento seguro da conexão. Ela deve permanecer protegida.

O certificado digital contém a chave pública e informações sobre a identidade do servidor, além da assinatura de uma autoridade certificadora ou do próprio emissor, no caso de um certificado autoassinado.

### 3. O que significa um certificado autoassinado?

É um certificado cuja assinatura foi realizada pelo próprio titular, sem a validação de uma autoridade certificadora externa. Por isso, navegadores e sistemas não o reconhecem automaticamente como confiável.

### 4. Por que o navegador apresenta um alerta de segurança?

Porque o certificado utilizado foi autoassinado e não pertence a uma cadeia de confiança reconhecida pelo navegador. Assim, ele não consegue confirmar de maneira independente a identidade do servidor.

### 5. Qual a diferença entre criptografar a comunicação e validar a identidade do servidor?

Criptografar significa proteger os dados transmitidos contra leitura por terceiros não autorizados.

Validar a identidade significa verificar se o servidor realmente corresponde à entidade indicada no certificado. Uma conexão pode estar criptografada mesmo quando a identidade do servidor não é considerada confiável, como ocorre neste laboratório.

### 6. Qual o papel de uma Autoridade Certificadora (CA)?

Uma CA é uma entidade responsável por emitir e assinar certificados digitais após realizar os procedimentos de validação aplicáveis. Os navegadores mantêm uma lista de autoridades confiáveis e utilizam essa confiança para verificar a cadeia de certificados apresentada pelo servidor.

### 7. Por que a chave privada não deve ser compartilhada ou publicada?

Porque ela é um elemento secreto utilizado nas operações criptográficas do servidor. Caso seja exposta, terceiros podem utilizá-la para se passar pelo servidor ou comprometer a segurança das comunicações. Por isso, deve ter acesso restrito e nunca ser incluída em repositórios públicos.

## 8. Encerramento

Para interromper e remover os containers e a rede criados pelo Docker Compose:

```powershell
docker compose down
```

Os arquivos do projeto permanecem na pasta local.

## 9. Observação de segurança

Este laboratório utiliza um certificado autoassinado apenas para fins educacionais. Em ambientes reais, devem ser utilizados certificados emitidos por autoridades certificadoras confiáveis, com proteção adequada da chave privada.

O parâmetro `-k` do curl deve ser utilizado somente em testes controlados, pois desativa a validação normal do certificado.