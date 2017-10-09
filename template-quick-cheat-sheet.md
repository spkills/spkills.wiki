https://golang.org/pkg/html/template/

https://github.com/valyala/quicktemplate


テンプレート内のfunction
```
"sub": func(a, b int) int { return a - b },
```
```
{{ if gt $page 1 }}
  <li><a href="?page={{ sub .Page 1 }}">&laquo;</a></li>
{{ else }}
  <li class="disabled"><span>&laquo;</span></li>
{{ end }}
```
↓
```
{% func Sub(a b int) %}
    {% code
       result := a - b 
    %}
   {%d= result %}
{% endfunc %}
```