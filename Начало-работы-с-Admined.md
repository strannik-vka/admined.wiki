## Установка
Мы можем установить Admined из NPM
<pre>npm install admined</pre>

## HTML-макет
Теперь нам нужно создать страницу с базовым html-макетем
<pre>
&lt;!DOCTYPE html&gt;
&lt;html lang=&quot;ru&quot;&gt;

&lt;head&gt;
    &lt;meta charset=&quot;UTF-8&quot;&gt;
    &lt;meta http-equiv=&quot;X-UA-Compatible&quot; content=&quot;IE=edge&quot;&gt;
    &lt;meta name=&quot;viewport&quot; content=&quot;width=device-width, initial-scale=1.0&quot;&gt;
    &lt;meta name=&quot;csrf-token&quot; content=&quot;значение csrf_token&quot;&gt;
    &lt;title&gt;Admined&lt;/title&gt;
&lt;/head&gt;

&lt;body&gt;
    &lt;div id=&quot;admined&quot;&gt;&lt;/div&gt;
    &lt;script src=&quot;/js/admin.js&quot;&gt;&lt;/script&gt;
&lt;/body&gt;

&lt;/html&gt;
</pre>

## admin.js
Создаем js файл который подключен в html странице
<pre>
// Импортируем admined
import Admined from 'admined';

// Создаем страницу
Admined.page('post', 'Новости', {...});
</pre>