
# Squarespace injections
Code Block
```html
<div id="mark" class="[set id]">[station id]</div>
```
Where [set id] are defined in 'root/config/preset/*.json'. 
[station id] example are 'abisko' or '53430' (Lund by SMHI data)

Blog Header Code Injection
```html
<!-- Visualizing Change Plots -->
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
<script src="https://nicklassundin.github.io/abisko-climate-plots/static/bundle.js"></script>
<link rel="stylesheet" href="https://nicklassundin.github.io/abisko-climate-plots/css/styles.css">
<!-- End Visualizing Change Plots -->
```
Blog Post Item Code Injection
```html
<!-- Visualizing Change Plots -->
<script> 
  var trig = function(){
    var div = document.getElementById("mark");
    var s = div.innerHTML
    console.log(s)
    div.innerHTML = "";
    div.setAttribute("id","mark"+s);
    var test =   "https://nicklassundin.github.io/abisko-climate-plots";
    var tmp = new URL(location.href+s);
    lib.renderSets(div, 
                   div.getAttribute("class"),
                   s,
                 test);
  }
  	window.onload = trig();
</script>
<!-- End Visualizing Change Plots -->
```