* Templating Library
* Link to handlebar cdn with handlebars.min.js at the end
* Put itinto a script tag and put into ```<head>``` of html.  It looks like html, but it is not html.
* Script tag needs an id and type.  The type should be ```type="text/x-handlebars-emplate"```
* Compile a template
```
var source   = document.getElementById("entry-template").innerHTML;
var template = Handlebars.compile(source);
```

* Title and body are referencing the keys called title and body within your object that you pass into your template.
```
<script id="entry-template" type="text/x-handlebars-template">
  <div class="entry">
    <h1>{{title}}</h1>
    <div class="body">
      {{body}}
    </div>
  </div>
</script>
```

### Steps to Take
1. Create your html where you want your objects to reside.
2. Iterate over your array of objects. Within the forEach code block, grab the html from the template.  Then compile it like so:
```
neighborhoodDataSet.forEach(nh => {
  const nhHtml = $('#neighborhood-template').html();
  const neighborHoodTemplate = Handlebars.compile(nhHtml);

```
Compiling creates a function.  In this case, neighborHoodTemplate is a function.

3. Pass data into function:
```
  const neighborhood = neighborHoodTemplate(nh);
})
```

4. Append to DOM