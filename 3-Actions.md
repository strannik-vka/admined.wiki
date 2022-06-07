В панели действий существуют 2 кнопки по умолчанию: Удалить, Добавить.<br>
Для того чтобы дополнительно добавить свои кнопки существует параметр actions, который принимает массив объектов, пример:
<pre>
Admined.page('post', 'Новости', {
    actions: [
        {
            href: 'https://vk.com/strannik_vka',
            text: 'Разработчик',
            target: '_blank'
        },
        {
            text: 'Тест',
            onClick: () => {
                alert('test');
            }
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
<td>selectedCount</td>
<td>boolean</td>
<td>false</td>
<td>Отображать счетчик выбранных записей на кнопке</td>
</tr>
<tr>
<tr>
<td>href</td>
<td>string</td>
<td></td>
<td>Ссылка для кнопки</td>
</tr>
<tr>
<td>target</td>
<td>string</td>
<td>self</td>
<td>Атрибут target если указана ссылка в href</td>
</tr>
<tr>
<td>text</td>
<td>string</td>
<td></td>
<td>Текст кнопки</td>
</tr>
<tr>
<td>onClick</td>
<td>function</td>
<td></td>
<td>JS функция для запуска по клику</td>
</tr>
</tbody>
</table>