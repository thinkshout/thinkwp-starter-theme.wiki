## General Concepts
This theme is tooled with [tailwind](https://tailwindcss.com/docs), [twig via timber](https://timber.github.io/docs/), [sass](https://sass-lang.com/), and [alpinejs](https://alpinejs.dev/) with an eye towards [component based implementation](https://wereheavyweight.medium.com/how-were-using-component-based-design-5f9e3176babb). The toolset allows for components to contain the majority if not all of their code in one file.

```twig
<div class="my-accordion bg-cool_gray-lt py-lg">
  <div class="container">
     <h2 class="underline font text-primary-color mb-sm">{{ post.accordion_block_header }}</h2>
     <div class="accordion">
        {% for section in post.accordion_block_sections %}
        <div x-data="{ section{{loop.index0}}open: false }">
           <h3 class="text-secondary-color" x-on:click="section{{loop.index0}}open = ! section{{loop.index0}}open">{{ section.title }}</h3>
           <p class="transition-all text-secondary-color" x-bind:class="section{{loop.index0}}open ? 'visible' : 'hidden'">{{ section.text }}</p>
        </div>
        {% endfor %}
     </div>
  </div>
</div>
```

