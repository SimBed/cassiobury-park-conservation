---
layout: default
title: Volunteer conservation in Cassiobury Park
---

<section class="hero">
  <div class="container">
    <div class="hero-content">
      <h1>Conservation<br>in Cassiobury Park</h1>
      <p class="hero-lead">
        <a class="hero-link" href="https://friendsofcassioburypark.org.uk/" target="_blank" rel="noopener">
          Friends of Cassiobury Park
        </a>
        (FoCP) typically organises 2 volunteer conservation sessions each month. Herts &amp; Middlesex Wildlife Trust leads a meadow-management session. A FoCP volunteer leads a session in the wetlands nature reserve.
        New volunteers are welcomed warmly. Visit the <a class="hero-link" href="https://friendsofcassioburypark.org.uk/" target="_blank" rel="noopener">FoCP</a> site to see how to join.
      </p>
      <p class="hero-note">
        This is my personal site, sharing my experiences volunteering with FoCP. I hope it gives an idea of what the mornings involve and encourages others to join in.
      </p>
      <!-- <div class="hero-actions">
        <a class="button button-primary" href="#recent-work">Recent activity</a>
      </div> -->
    </div>
  </div>
</section>

<div class="container activity-section" id="recent-work">
  <div class="section-heading">
    <div>
      <h2>Recent activity</h2>
    </div>
  </div>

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