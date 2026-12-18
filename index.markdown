---
layout: default
title: Posts
---

<div class="container">

  <div class="mb-5">
    <p class="">
      Twice a month <a href='https://friendsofcassioburypark.org.uk/' target='_blank'>Friends of Cassiobury Park</a> organises conservation work sessions in the park. One session in the month is led by Herts & Middlesex Wildlife Trust and typically involves meadow management, while the second session is led by a Friends of Cassiobury Park volunteer and involves maintaining the wetlands nature reserve.
    </p>
  </div>

  <h2 class="mb-4">Recent Activity</h2>

  <div class="row g-4">

    {% for post in site.posts %}
      <div class="col-md-6 col-lg-4">

        <article class="card h-100">
          {% if post.images %}
            <div class="report-thumbnail">
              <img
                src="{{ post.images_path | append: '/' | append: post.images[0].file | relative_url }}"
                alt="{{ post.images[0].caption | default: post.title }}">
            </div>
          {% endif %}
          
          <div class="card-body">
            <h3 class="h5">
              <a href="{{ post.url | relative_url }}"
                 class="text-decoration-none">
                {{ post.title }}
              </a>
            </h3>

            <div class="text-muted small mb-2">
              {{ post.date | date: "%-d %B %Y" }}
            </div>

            {% if post.location %}
              <div class="small mb-2">
                {{ post.location }}
              </div>
            {% endif %}

            {% if post.status %}
              <span class="badge text-bg-secondary">
                {{ post.status }}
              </span>
            {% endif %}
          </div>

        </article>

      </div>
    {% endfor %}

  </div>

</div>