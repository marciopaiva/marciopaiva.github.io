---
name: Infinispan Hot Rod (Rust e PHP)
title: Infinispan Hot Rod (Rust e PHP)
tools: [Rust, PHP, Infinispan]
image:
description: Cliente Hot Rod em Rust puro para Infinispan e Red Hat Data Grid, publicado no crates.io, e a extensão PHP construída sobre ele, instalada pelo PIE, com pacotes para Laravel, Symfony e PSR.
packages:
  - name: Cliente Rust
    group: rust
    id: hotrod-protocol
    icon: brand-rust
    description: O cliente Hot Rod assíncrono, sobre o Tokio, com TLS via rustls e sem OpenSSL.
    registry: crates.io
    install: https://crates.io/crates/hotrod-protocol
    code: https://github.com/marciopaiva/infinispan-hotrod-rs
  - name: Extensão PHP
    group: php-ext
    id: pie install marciopaiva/infinispan-php
    icon: brand-php
    description: Binários prontos para PHP 8.2 a 8.5, Linux e macOS, com e sem thread safety.
    registry: PIE
    install: https://packagist.org/packages/marciopaiva/infinispan-php
    code: https://github.com/marciopaiva/infinispan-php
  - name: Laravel
    group: php
    id: marciopaiva/infinispan-laravel
    icon: brand-laravel
    description: Cache store, locks atômicos e driver de sessão para Laravel 12 e 13.
    registry: Packagist
    install: https://packagist.org/packages/marciopaiva/infinispan-laravel
    code: https://github.com/marciopaiva/infinispan-laravel
  - name: Symfony
    group: php
    id: marciopaiva/infinispan-symfony
    icon: brand-symfony
    description: Cache adapter, session handler, lock store e bundle para Symfony 7.4 e 8.
    registry: Packagist
    install: https://packagist.org/packages/marciopaiva/infinispan-symfony
    code: https://github.com/marciopaiva/infinispan-symfony
  - name: PSR
    group: php
    id: marciopaiva/infinispan-psr
    icon: puzzle
    description: Caches PSR-16 e PSR-6 e um session handler, para qualquer outro framework.
    registry: Packagist
    install: https://packagist.org/packages/marciopaiva/infinispan-psr
    code: https://github.com/marciopaiva/infinispan-psr
  - name: Stubs
    group: php
    id: marciopaiva/infinispan-stubs
    icon: code
    description: Stubs da extensão para IDEs, PHPStan e Psalm.
    registry: Packagist
    install: https://packagist.org/packages/marciopaiva/infinispan-stubs
    code: https://github.com/marciopaiva/infinispan-stubs
  - name: Laravel for Rust
    group: rust
    id: laravel-rust-infinispan
    icon: brand-rust
    description: Drivers de cache e sessão para o Laravel for Rust, sobre o cliente Rust.
    registry: crates.io
    install: https://crates.io/crates/laravel-rust-infinispan
    code: https://github.com/marciopaiva/laravel-rust-infinispan
---

<header class="hero">
  <div class="container">
    <div class="mb-3">
      {% for tool in page.tools %}
        <span class="badge badge-outline mx-1">{{ tool }}</span>
      {% endfor %}
    </div>
    <h1 class="hero-title">Infinispan Hot Rod</h1>
    <p class="hero-description mt-2">
      Um cliente para o Infinispan e o Red Hat Data Grid escrito em Rust puro,
      sem biblioteca C e sem JVM, e a extensão PHP construída sobre ele.
    </p>
    <div class="mt-4 d-flex flex-wrap justify-content-center gap-2">
      {% include ui/button.html href="https://marciopaiva.github.io/infinispan-hotrod-rs/" external=true color="primary" icon="brand-rust" text="Guia do Rust" %}
      {% include ui/button.html href="https://marciopaiva.github.io/infinispan-php/" external=true color="primary" icon="brand-php" text="Guia do PHP" %}
      {% include ui/button.html href="https://github.com/marciopaiva/infinispan-hotrod-rs" external=true color="primary" outline=true icon="brand-github" text="GitHub" %}
    </div>
  </div>
</header>

<div class="row row-cards">
  <div class="col-md-4">
    <div class="card card-sm h-100">
      <div class="card-body text-center">
        <div class="avatar avatar-lg bg-primary-lt mb-3" aria-hidden="true">
          {% include ui/icon.html icon="checklist" color="currentColor" size="48" %}
        </div>
        <h3 class="card-title">Paridade com os clientes oficiais</h3>
        <p class="text-muted">
          Cobre todas as linhas da
          <a href="https://infinispan.org/hotrod-clients/" target="_blank" rel="noopener">tabela de comparação</a>
          dos clientes Hot Rod: cluster, TLS, SASL, query, continuous query,
          listeners, near cache, transações e contadores.
        </p>
      </div>
    </div>
  </div>
  <div class="col-md-4">
    <div class="card card-sm h-100">
      <div class="card-body text-center">
        <div class="avatar avatar-lg bg-primary-lt mb-3" aria-hidden="true">
          {% include ui/icon.html icon="arrows-exchange" color="currentColor" size="48" %}
        </div>
        <h3 class="card-title">Dados compartilhados com o Java</h3>
        <p class="text-muted">
          Com ProtoStream, o que o Rust ou o PHP grava, o cliente Java lê e
          consulta, e o contrário também. O CI confere isso a cada mudança.
        </p>
      </div>
    </div>
  </div>
  <div class="col-md-4">
    <div class="card card-sm h-100">
      <div class="card-body text-center">
        <div class="avatar avatar-lg bg-primary-lt mb-3" aria-hidden="true">
          {% include ui/icon.html icon="bolt" color="currentColor" size="48" %}
        </div>
        <h3 class="card-title">Testado contra servidores reais</h3>
        <p class="text-muted">
          Nó único, cluster, TLS e dois clusters, do Infinispan 15.0 ao 16.3.
          Os exemplos dos guias também rodam no CI.
        </p>
      </div>
    </div>
  </div>
</div>

<div class="hr-text mt-5">Documentação</div>

<div class="row row-cards">
  <div class="col-md-4">
    <a href="https://marciopaiva.github.io/infinispan-hotrod-rs/" target="_blank" rel="noopener" class="card card-link h-100 text-decoration-none">
      <div class="card-status-top bg-primary"></div>
      <div class="card-body">
        <div class="d-flex align-items-center mb-2">
          <span class="avatar bg-primary-lt me-3">{% include ui/icon.html icon="brand-rust" %}</span>
          <h3 class="card-title mb-0">Guia do cliente Rust</h3>
        </div>
        <p class="text-muted mb-0">
          Do primeiro servidor até query, listeners, transações, ProtoStream e
          administração remota.
        </p>
      </div>
    </a>
  </div>
  <div class="col-md-4">
    <a href="https://marciopaiva.github.io/infinispan-php/" target="_blank" rel="noopener" class="card card-link h-100 text-decoration-none">
      <div class="card-status-top bg-primary"></div>
      <div class="card-body">
        <div class="d-flex align-items-center mb-2">
          <span class="avatar bg-primary-lt me-3">{% include ui/icon.html icon="brand-php" %}</span>
          <h3 class="card-title mb-0">Guia da extensão PHP</h3>
        </div>
        <p class="text-muted mb-0">
          Instalação pelo PIE, cada recurso da extensão e um capítulo sobre
          Laravel, Symfony e PSR.
        </p>
      </div>
    </a>
  </div>
  <div class="col-md-4">
    <a href="https://docs.rs/hotrod-protocol" target="_blank" rel="noopener" class="card card-link h-100 text-decoration-none">
      <div class="card-status-top bg-primary"></div>
      <div class="card-body">
        <div class="d-flex align-items-center mb-2">
          <span class="avatar bg-primary-lt me-3">{% include ui/icon.html icon="braces" %}</span>
          <h3 class="card-title mb-0">Referência da API</h3>
        </div>
        <p class="text-muted mb-0">
          A documentação de cada tipo e função do <code class="text-nowrap">hotrod-protocol</code>,
          no docs.rs.
        </p>
      </div>
    </a>
  </div>
</div>

<div class="hr-text mt-5">Pacotes</div>

<h3 class="mb-3">{% include ui/icon.html icon="brand-rust" %} Rust</h3>
<div class="row row-cards mb-4">
{% assign group = page.packages | where: "group", "rust" %}
{% for p in group %}
  <div class="col-md-6">
    <article class="card h-100">
      <div class="card-body">
        <div class="d-flex align-items-center mb-2">
          <span class="avatar bg-primary-lt me-3">{% include ui/icon.html icon=p.icon %}</span>
          <div>
            <h3 class="card-title mb-0">{{ p.name }}</h3>
            <div class="text-muted small"><code>{{ p.id }}</code></div>
          </div>
        </div>
        <p class="text-muted mb-0">{{ p.description }}</p>
      </div>
      <div class="card-footer d-flex gap-2">
        {% include ui/button.html href=p.install external=true color="primary" class="flex-fill" icon="package" text=p.registry %}
        {% include ui/button.html href=p.code external=true color="primary" outline=true class="flex-fill" icon="brand-github" text="Código" %}
      </div>
    </article>

  </div>
{% endfor %}
</div>

<h3 class="mb-3">{% include ui/icon.html icon="brand-php" %} PHP</h3>
{% assign ext = page.packages | where: "group", "php-ext" | first %}
<div class="card mb-3">
  <div class="card-body">
    <div class="row align-items-center g-3">
      <div class="col-auto">
        <span class="avatar avatar-lg bg-primary-lt">{% include ui/icon.html icon=ext.icon size="48" %}</span>
      </div>
      <div class="col">
        <h3 class="card-title mb-1">{{ ext.name }}</h3>
        <p class="text-muted mb-2">{{ ext.description }}</p>
        <code class="d-inline-block p-2">{{ ext.id }}</code>
      </div>
      <div class="col-md-auto d-flex gap-2">
        {% include ui/button.html href=ext.install external=true color="primary" icon="package" text=ext.registry %}
        {% include ui/button.html href=ext.code external=true color="primary" outline=true icon="brand-github" text="Código" %}
      </div>
    </div>
  </div>
</div>
<div class="row row-cards">
{% assign group = page.packages | where: "group", "php" %}
{% for p in group %}
  <div class="col-md-6 col-xl-3">
    <article class="card h-100">
      <div class="card-body">
        <div class="d-flex align-items-center mb-2">
          <span class="avatar bg-primary-lt me-3">{% include ui/icon.html icon=p.icon %}</span>
          <div>
            <h3 class="card-title mb-0">{{ p.name }}</h3>
            <div class="text-muted small"><code>{{ p.id }}</code></div>
          </div>
        </div>
        <p class="text-muted mb-0">{{ p.description }}</p>
      </div>
      <div class="card-footer d-flex gap-2">
        {% include ui/button.html href=p.install external=true color="primary" class="flex-fill" icon="package" text=p.registry %}
        {% include ui/button.html href=p.code external=true color="primary" outline=true class="flex-fill" icon="brand-github" text="Código" %}
      </div>
    </article>

  </div>
{% endfor %}
</div>

<div class="hr-text mt-5">Saiba mais</div>

<div class="row row-cards mb-4">
  <div class="col-md-6">
    <a href="{{ '/blog/infinispan-rust-e-php' | relative_url }}" class="card card-link h-100 text-decoration-none">
      <div class="card-body d-flex align-items-center">
        <span class="avatar avatar-md bg-primary-lt me-3">{% include ui/icon.html icon="news" %}</span>
        <div>
          <h3 class="card-title mb-1">Infinispan em Rust e PHP: um cliente Hot Rod do zero</h3>
          <div class="text-muted">A história do projeto e como experimentar em poucos minutos.</div>
        </div>
      </div>
    </a>
  </div>
  <div class="col-md-6">
    <a href="https://github.com/marciopaiva/infinispan-hotrod-rs/discussions" target="_blank" rel="noopener" class="card card-link h-100 text-decoration-none">
      <div class="card-body d-flex align-items-center">
        <span class="avatar avatar-md bg-primary-lt me-3">{% include ui/icon.html icon="message-circle" %}</span>
        <div>
          <h3 class="card-title mb-1">Perguntas e ideias</h3>
          <div class="text-muted">Nas Discussions do GitHub. Bugs vão nas issues.</div>
        </div>
      </div>
    </a>
  </div>
</div>
