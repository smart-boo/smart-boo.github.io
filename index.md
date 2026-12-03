---
layout: default
title: Inicio
description: Informática, redes, domótica y tecnología en general.
---

<section class="hero">
  <div class="container">

    <span class="eyebrow">
      TECNOLOGÍA · INFORMÁTICA · DOMÓTICA
    </span>

    <h1>
      Explorando tecnología,<br>
      <span>un paso a la vez.</span>
    </h1>

    <p class="hero-description">
     Bienvenidos a Smart Bó!. 
     Acá aprenderemos juntos sobre informática, redes, domótica, y tecnología en general, y como afecta nuestras vidas. 
     Aprendamos juntos!
    </p>

    <a href="#latest" class="primary-button">
      Explorá los artículos →
    </a>

  </div>
</section>

<section class="articles-section" id="latest">
  <div class="container">

    <div class="section-heading">
      <div>
        <span class="eyebrow">EL BLOG</span>
        <h2>Últimos artículos</h2>
      </div>

      <span class="article-count">
        {{ site.posts | size }}
        {% if site.posts.size == 1 %}
          artículo
        {% else %}
          artículos
        {% endif %}
      </span>
    </div>

    <div class="article-grid">

      {% for post in site.posts %}

        <article class="article-card">

          <div class="article-meta">
            <span>
              {% include date-es.html date=post.date %}
            </span>

            {% if post.categories.size > 0 %}
              <span class="category">
                {{ post.categories | first }}
              </span>
            {% endif %}
          </div>

          <h3>
            <a href="{{ post.url | relative_url }}">
              {{ post.title }}
            </a>
          </h3>

          <p>
            {{ post.description | default: post.excerpt
              | strip_html | truncate: 150 }}
          </p>

          <a class="read-more"
             href="{{ post.url | relative_url }}">
            Leer artículo →
          </a>

        </article>

      {% endfor %}

      {% if site.posts.size == 0 %}

        <p class="empty-state">
              Los primeros articulos se vienen!
        </p>

      {% endif %}

    </div>
  </div>
</section>

<section class="about-strip">
  <div class="container">
     <h2>Seamos curiosos, seamos _smart_.</h2>
    <p>
      La tecnología no para de cambiar.
      No paremos de aprender.
    </p>
  </div>
</section>
