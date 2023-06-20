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