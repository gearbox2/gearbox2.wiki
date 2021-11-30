* HTML stands for _Hypertext Markup Language_.
* `<!DOCTYPE html>` tells the browser you're using **HTML5** (which came out in 2014). 
* The `main` HTML5 tag helps search engines and other developers find the _main content_ of your page.
* Any markup with _information_ related to the document would go into the `head` tag. 
  * metadata elements, such as `link`, `meta`, `title`, and `style`, typically go inside the `head` element.
* you can style your `body` element just like any other HTML element, and all your other elements will _inherit_ your `body` element's styles.
* Note: The `section` element is also new with HTML5, and has a slightly different semantic meaning than `article`. An `article` is for _standalone content_, and a `section` is for _grouping thematically related content_. 
  *They can be used within each other, as needed. For example, if a book is the `article`, then each chapter is a `section`. When there's no relationship between groups of content, then use a `div`.

```html
<!--
This is a simple html document. 
-->
<!DOCTYPE html>
<html>
 <head>
   <meta />
  </head>

<body>
  <header>
    <h1>Training with Camper Cat</h1>
    <nav>
      <ul>
        <li><a href="#stealth">Stealth &amp; Agility</a></li>
        <li><a href="#combat">Combat</a></li>
        <li><a href="#weapons">Weapons</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section id="stealth">
      <h2>Stealth &amp; Agility Training</h2>
      <article><h3>Climb foliage quickly using a minimum spanning tree approach</h3></article>
      <article><h3>No training is NP-complete without parkour</h3></article>
    </section>

    <section id="combat">
      <h2>Combat Training</h2>
      <article><h3>Dispatch multiple enemies with multithreaded tactics</h3></article>
      <article><h3>Goodbye world: 5 proven ways to knock out an opponent</h3></article>
    </section>

    <section id="weapons">
      <h2>Weapons Training</h2>
      <article><h3>Swords: the best tool to literally divide and conquer</h3></article>
      <article><h3>Breadth-first or depth-first in multi-weapon training?</h3></article>
    </section>
  </main>
  <footer>&copy; 2018 Camper Cat</footer>

</body>
</html>
```