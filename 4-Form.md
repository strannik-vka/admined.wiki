Параметр form служит для создания полей в форме добавления новой записи, эти поля автоматически отображаются в фильтре записей и в списке записей, например:
<pre>
Admined.page('post', 'Новости', {
    form: [
        {
            name: 'name',
            placeholder: 'Название'
        },
        {
            name: 'text',
            placeholder: 'Текст',
            type: 'text'
        },
        ...
    ]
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
<td>name</td>
<td>string</td>
<td></td>
<td>Определяет уникальное имя элемента формы, используется при отправке данных на сервер</td>
</tr>
<tr>
<td>placeholder</td>
<td>string</td>
<td></td>
<td>Название поля</td>
</tr>
<tr>
<td>description</td>
<td>string</td>
<td></td>
<td>Подсказка поля</td>
</tr>
<tr>
<td>readonly</td>
<td>boolean</td>
<td>false</td>
<td>При значении true такое поле не будет выводиться в форме добавления и не может изменяться пользователем при редактировании записи</td>
</tr>
</tbody>
</table>