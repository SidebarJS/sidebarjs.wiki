## How can i setup SidebarJS?
#### Download files
Download and save all files
```ssh
$ npm install sidebarjs --save
```

Insert _sidebarjs.min.css_ and _sidebarjs.min.js_ in your index.html.

```html
<head>

  <link rel="stylesheet" href="node_modules/sidebarjs/dist/css/sidebarjs.min.css">

</head>
<body>

  <script src="node_modules/sidebarjs/dist/js/sidebarjs.min.js"></script>

</body>
```

#### Create SidebarJS element
Write **[sidebarjs]** attribute inside a tag (div, aside, or whatever you want).
```html
<div sidebarjs>
  <div>Title</div>
  <nav>
    <a href="link">Home</a>
    <a href="link">About</a>
    <a href="link">Contacts</a>
  </nav>
</div>
```

#### Trigger button
Do you need a trigger button for open/close SidebarJS? Just put **[sidebarjs-toggle]** attribute inside a tag and it's done!
```html
<div sidebarjs-toggle>Open/Close</div>
```

#### Init
When you have files, [sidebarjs] and [sidebarjs-toggle] you can init your SidebarJS Module like:
```js
var sidebarjs = new SidebarJS()
```

#### Full file example
```html
<head>

  <link rel="stylesheet" href="node_modules/sidebarjs/dist/css/sidebarjs.min.css">

</head>
<body>

  <div sidebarjs-toggle>Open/Close</div>

  <div sidebarjs>
    <div>Title</div>
    <nav>
      <a href="link">Home</a>
      <a href="link">About</a>
      <a href="link">Contacts</a>
    </nav>
  </div>

  <script src="node_modules/sidebarjs/dist/js/sidebarjs.min.js"></script>
  <script>
    // Init SidebarJS
    var sidebarjs = new SidebarJS();
  </script>

</body>
```