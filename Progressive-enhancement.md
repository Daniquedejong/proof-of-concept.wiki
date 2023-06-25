## Responsive

Om de website mooi responsive te maken heb ik dit stukje code in de css gebruikt.

``` css
.employees {
  display: grid;
  --columns: 1;
  grid-template-columns: repeat(var(--columns), 1fr);
  z-index: 0;
}

@media all and (min-width: 550px) {
  .employees {
    --columns: 2;
  }
}
@media all and (min-width: 700px) {
  .employees {
    --columns: 3;
  }
}
@media all and (min-width: 1000px) {
  .employees {
    --columns: 4;
  }
}
@media all and (min-width: 1200px) {
  .employees {
    --columns: 5;
  }
}
```

## Volgorde code

Ik maak elke website op de volgorde:
1. HTML en Node
2. CSS
3. Javascript

Zo weet ik dat ik optijd met de basis van een website klaar ben en dan kan ik daarna nog overige dingen toevoegen aan bijvoorbeeld de styling.

Hieronder zie je bijvoorbeeld dat ik eerst html en node erin zet.


``` html
<%- include('./partials/head') %>

  <h1>Aanwezigheid</h1>
  <h2>Donderdag 22 Juni <%= currentTime %></h2>

  <section class="employees">
    <% employees.forEach(item=> { %>
      <div class="employees-per-one">
        <h2><%= item.name %></h2>

        <!-- foto uit de API -->
        <% if(item.avatar) { %>
          <img
            src="<%= item.avatar %>"
            loading="lazy"
            alt="fotoProduct"
            class="foto"
          />
        <!-- Placeholder foto-->
        <% }else{ %>
          <img
            src="/public/assets/werktijden-nl[2795].svg"
            alt="placeholder-werktijden"
            class="foto"
          />
          <% } %>
```