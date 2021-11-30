* `<!DOCTYPE html>` tells the browser you're using HTML5 
* The `main` HTML5 tag helps search engines and other developers find the main content of your page
* Any markup with `information` about your page would go into the `head` tag. 
* Any markup with the `content` of the page (what displays for a user) would go into the `body` tag.
* Metadata elements, such as `link`, `meta`, `title`, and `style`, typically go inside the `head` element.
* every HTML page has a `body` element, and that its `body` element can also be styled with CSS. 
* you can style your `body` element just like any other HTML element, and all your other elements will inherit your `body` element's styles.
* trivia: HTML5 came out in 2014.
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