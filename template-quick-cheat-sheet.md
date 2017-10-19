https://golang.org/pkg/html/template/

https://github.com/valyala/quicktemplate


# structの考え方

* qtpl側に構造体の定義をおいておく。
* 呼び出し側で、構造体の中身を定義。
* WriteHogePage(p)



* qtpl側で他パッケージの構造体等を定義する際は {% import %}を忘れないように。特にmain等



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