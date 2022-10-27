```
<!DOCTYPE html>
<html>
<head>
<meta http-equiv="content-type" content="text/html; charset=utf-8" />
        <title></title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/simplemde/latest/simplemde.min.css">
  <script src="https://cdn.jsdelivr.net/simplemde/latest/simplemde.min.js"></script>
</head>
<body>
<textarea id="text"></textarea> 
  <script>
    var simplemde = new SimpleMDE({ element: 
document.getElementById("text") 
,showIcons: ["code", "table"]
});
  </script>
</body>
</html>
```