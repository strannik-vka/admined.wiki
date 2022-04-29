Параметр preview служит для создания предпросмотра перед добавлением новой записи, например:
<pre>
Admined.page('post', 'Новости', {
    preview: {
        htmlUrl: 'http://localhost/news/preview'
    }
});
</pre>
Список всех доступных параметров для объекта
<table>
<thead>
<tr>
<th>Параметр</th>
<th>Тип</th>
<th>По-умолчанию</th>
<th>Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td>html</td>
<td>url</td>
<td></td>
<td>Ссылка где находится html кусок для предпросмотра</td>
</tr>
<tr>
<td>selector</td>
<td>string</td>
<td>body</td>
<td>При необходимости можно указать селектор на конкретный html кусок</td>
</tr>
<tr>
<tr>
<td>styles</td>
<td>url</td>
<td>стили из html</td>
<td>При необходимости можно отдельно указать ссылку на стили для html куска</td>
</tr>
<td>render</td>
<td>function</td>
<td></td>
<td>Функция предназначена для гибкого отображения данных в html куске, запускается после автоматической вставки данных из формы в html кусок, принимает параметры: render(html, data, callback) html - html кусок предпросмотра, data - данные из формы, callback - функция для возврата измененного html куска</td>
</tr>
</tbody>
</table>