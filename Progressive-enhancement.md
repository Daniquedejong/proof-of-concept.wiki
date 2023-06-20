## Responsive

Om de website mooi responsive te maken heb ik dit stukje code in de css gebruikt.

``` css
.employees {
  display: grid;
  --columns: 1;
  grid-template-columns: repeat(var(--columns), 1fr);
  z-index: 0;
}

.employees-per-one {
  position: relative;
  text-align: center;
  background-color: var(--container);
  border-radius: 8px;
  box-shadow: 0px 0px 10px 1px rgba(203, 203, 203, 0.5);
  padding: 20px;
  margin: 15px;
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