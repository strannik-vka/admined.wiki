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
<tr>
<td>center</td>
<td>boolean</td>
<td>false</td>
<td>При значении true текст в списке записей будет по центру</td>
</tr>
<tr>
<td>filter</td>
<td>boolean|string</td>
<td>true</td>
<td>При значении false поле не будет отображаться в фильтре, следовательно поле не будет отображаться в списке записей<br>
При значении 'readonly' поле в фильтре не может изменяться пользователем</td>
</tr>
<tr>
<td>type</td>
<td>string</td>
<td>string</td>
<td>Устанавливает тип поля, возможные типы:<br>
string - Строковое поле<br>
text - Текстовое поле<br>
texteditor - Визуальный редактор<br>
file - Выбор файла<br>
switch - Переключение<br>
datetime - Дата и время<br>
select - Выбор из списка<br>
constructor - Конструктор, в этой области можно создавать любые поля
</td>
</tr>
<tr>
<td>url</td>
<td>string</td>
<td></td>
<td>Ajax поиск другому разделу из админки, указывать url, например: /admin/user, актуально при type: 'select'</td>
</tr>
<tr>
<td>defaultOption</td>
<td>boolean</td>
<td>true</td>
<td>При значении false, пустой option в select не отображается, актуально при type: 'select'</td>
</tr>
<tr>
<td>upload_queue</td>
<td>boolean</td>
<td>true</td>
<td>Загрузка файлов по очереди (для массива файлов), актуально при type: 'file'</td>
</tr>
<tr>
<td>href</td>
<td>string</td>
<td></td>
<td>Ссылка открывается по клику на поле в списке записей, может содержать {ключ} из любого поля, к примеру: /admin?admined_model=comment&post_id={id}</td>
</tr>
<tr>
<td>target</td>
<td>string</td>
<td>self</td>
<td>Атрибут target если указана ссылка в href</td>
</tr>
</tbody>
</table>