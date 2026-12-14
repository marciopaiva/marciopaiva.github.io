---
title: "Infinispan em Rust e PHP: um cliente Hot Rod do zero"
description: "Apresento o hotrod-protocol, um cliente Hot Rod em Rust puro para Infinispan e Red Hat Data Grid, e a extensão PHP construída sobre ele, com pacotes para Laravel, Symfony e PSR: por que comecei, o que já funciona e como experimentar em poucos minutos."
tags: [Tecnologia, Rust, PHP, Infinispan, Open Source, Cache]
style: fill
color: primary
comments: true
---

Olá, leitor(a)!

Quero apresentar um projeto pessoal que ocupou boa parte dos meus últimos meses: o **[hotrod-protocol](https://github.com/marciopaiva/infinispan-hotrod-rs)**, um cliente para o **Infinispan** escrito em **Rust**, e a **extensão PHP** construída em cima dele.

## 1. O que é o Infinispan, e por que um cliente novo

O [Infinispan](https://infinispan.org) é um banco de dados distribuído em memória, open source, mantido pela comunidade e base do **Red Hat Data Grid**. Ele é muito usado como cache distribuído em ambientes corporativos, principalmente onde já existe OpenShift e o ecossistema Red Hat.

As aplicações conversam com ele por um protocolo binário chamado **Hot Rod**. Existem clientes oficiais para Java, Go, JavaScript, C++, .NET e Python, mas não havia um cliente em Rust, e o PHP não tinha um cliente Hot Rod mantido. Na prática, quem usa PHP acaba acessando o Infinispan pela API REST, ou desiste e coloca outro cache na frente.

Esse foi o ponto de partida: escrever o protocolo do zero em Rust, sem biblioteca C e sem JVM por baixo, e depois levar esse cliente para o PHP.

## 2. O cliente em Rust

O `hotrod-protocol` cobre quase tudo o que o cliente Java oferece:

- a API de cache completa, com expiração, operações versionadas e operações em lote;
- **roteamento ciente do cluster**: o cliente acompanha a topologia e manda cada requisição direto ao nó dono da chave;
- autenticação com SCRAM, DIGEST, PLAIN e OAUTHBEARER, e TLS via `rustls`, sem OpenSSL;
- listeners, near cache, transações, contadores distribuídos e multimap;
- query remota com Ickle, **continuous query**, execução de tarefas remotas e administração remota;
- **ProtoStream**, o formato do cliente Java: o que o Rust grava, o Java lê e consulta, e o contrário também;
- configuração por URI `hotrod://` e failover entre clusters.

Com isso ele cobre todas as linhas da [tabela de comparação dos clientes Hot Rod](https://infinispan.org/hotrod-clients/) do site do Infinispan.

Ele é assíncrono, sobre o Tokio, e está publicado no [crates.io](https://crates.io/crates/hotrod-protocol). O CI roda os testes contra servidores Infinispan reais em quatro cenários: nó único, cluster, TLS e dois clusters. Um job a mais confere, contra o cliente Java oficial, que os dois leem os dados um do outro.

## 3. A extensão PHP

A extensão `infinispan` empacota o cliente Rust com o [ext-php-rs](https://github.com/davidcole1340/ext-php-rs) e mantém as conexões abertas entre requisições. Assim, um worker do PHP-FPM não paga uma conexão e uma autenticação novas a cada request. Ela traz para o PHP quase tudo o que o cliente Rust faz, inclusive query, continuous query e ProtoStream.

Ela é instalada com o [PIE](https://github.com/php/pie), o novo instalador de extensões do PHP, a partir de binários prontos para PHP 8.2 a 8.5:

- Linux x86_64 e arm64, com glibc 2.28 ou mais novo (RHEL 8 em diante, Debian 11, Ubuntu 20.04) ou musl (Alpine);
- macOS, em Apple Silicon e Intel;
- com ou sem thread safety, então funciona tanto no PHP-FPM quanto no FrankenPHP.

Em volta dela vieram os pacotes para os frameworks:

- **[infinispan-laravel](https://github.com/marciopaiva/infinispan-laravel)**: cache store, locks atômicos e driver de sessão para Laravel;
- **[infinispan-symfony](https://github.com/marciopaiva/infinispan-symfony)**: cache adapter, session handler e lock store para Symfony, com bundle;
- **[infinispan-psr](https://github.com/marciopaiva/infinispan-psr)**: caches PSR-16 e PSR-6 e um session handler, para qualquer outro framework;
- **[laravel-rust-infinispan](https://github.com/marciopaiva/laravel-rust-infinispan)**: drivers de cache e sessão para o Laravel for Rust, usando o cliente Rust direto.

## 4. Experimente em poucos minutos

Suba um servidor com Docker ou Podman:

```bash
docker run --name infinispan -p 11222:11222 \
  -e USER="admin" -e PASS="password" \
  infinispan/server:16.3
```

Crie um cache para os exemplos:

```bash
curl --digest -u admin:password -X POST \
  -H "Content-Type: application/json" \
  -d '{"distributed-cache":{"mode":"SYNC"}}' \
  http://127.0.0.1:11222/rest/v2/caches/demo
```

Em Rust, com `hotrod-protocol = "0.13"` e `tokio` no `Cargo.toml`:

```rust
use hotrod_protocol::{Expiration, HotRodClient};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = HotRodClient::builder()
        .servers(["127.0.0.1:11222"])
        .scram("admin", "password")
        .connect()
        .await?;
    let cache = client.cache("demo");

    cache
        .put(b"hello", b"world", Expiration::Default, Expiration::Default)
        .await?;
    let value = cache.get(b"hello").await?;
    println!("{:?}", value.map(|v| String::from_utf8_lossy(&v).into_owned()));
    Ok(())
}
```

Em PHP, depois de `pie install marciopaiva/infinispan-php`:

```php
$client = new Infinispan\Client([
    'servers' => '127.0.0.1:11222',
    'username' => 'admin',
    'password' => 'password',
]);
$cache = $client->cache('demo');

$cache->put('greeting', 'Hello from PHP', 300); // TTL em segundos
echo $cache->get('greeting'), "\n"; // Hello from PHP
echo $cache->get('hello'), "\n";    // world, gravado pelo exemplo em Rust
```

Repare na última linha: o PHP lê o valor que o Rust gravou. Os dois falam o mesmo protocolo e compartilham os mesmos dados.

No Laravel, depois do `composer require marciopaiva/infinispan-laravel`, bastam algumas linhas no `.env`:

```bash
CACHE_STORE=infinispan
SESSION_DRIVER=infinispan
INFINISPAN_SERVERS=127.0.0.1:11222
INFINISPAN_USERNAME=admin
INFINISPAN_PASSWORD=password
```

E um comando cria os caches que o store, os locks e as sessões usam:

```bash
php artisan infinispan:caches
```

## 5. Documentação

Cada cliente tem um guia, no formato dos guias dos clientes oficiais do Infinispan, do primeiro servidor até query, listeners, transações e ProtoStream. Todos os exemplos dos guias rodam no CI contra um servidor real, então o código que está lá funciona.

- **[Guia do cliente Rust](https://marciopaiva.github.io/infinispan-hotrod-rs/)**, e a referência da API no [docs.rs](https://docs.rs/hotrod-protocol);
- **[Guia da extensão PHP](https://marciopaiva.github.io/infinispan-php/)**, com a instalação pelo PIE e um capítulo sobre os pacotes para Laravel, Symfony e PSR.

## 6. O que ainda falta

Os dois ainda estão antes da versão 1.0, e os READMEs listam o que ainda não existe. O cliente Rust não tem autenticação GSSAPI nem propagação de trace-context para o servidor. A extensão PHP não tem os filtros de listener do lado do servidor e não tem binários para Windows.

O time do Infinispan revisou o projeto e sugeriu quatro melhorias: flags de operação, um marshaller Protobuf para interoperar com os outros clientes, URIs `hotrod://` e documentação em AsciiDoc. As quatro já foram entregues.

## 7. Onde acompanhar

Tudo é open source, sob as licenças MIT e Apache 2.0:

- [github.com/marciopaiva/infinispan-hotrod-rs](https://github.com/marciopaiva/infinispan-hotrod-rs): o cliente Rust e o código da extensão;
- [github.com/marciopaiva/infinispan-php](https://github.com/marciopaiva/infinispan-php): o pacote PIE e os binários.

Se você usa Infinispan ou Red Hat Data Grid, principalmente com PHP, vale experimentar. Perguntas e ideias são bem-vindas nas [Discussions](https://github.com/marciopaiva/infinispan-hotrod-rs/discussions), e bugs nas [issues](https://github.com/marciopaiva/infinispan-hotrod-rs/issues).
