<html><body>
<!--StartFragment--><html><head></head><body><h1>Property Sales Server – Wiki</h1>
<h2>1. Назначение</h2>
<p>Сервис для размещения и поиска объявлений о продаже недвижимости (квартиры, частные дома, гаражи, земельные участки). Предоставляет REST‑API для CRUD‑операций с объявлениями (Listing) и учётными записями пользователей.</p>
<hr>
<h2>2. Стек технологий</h2>

Слой | Технологии
-- | --
Ядро | Java 17, Spring Boot 3
Данные | Spring Data JPA, PostgreSQL (DDL — sql/property_db_schema.sql)
Маппинг | ModelMapper
Безопасность | Spring Security (security.User, роли из models.types.Role)
Сборка | Maven Wrapper (mvnw)
Тесты | Spring Boot Test


<blockquote>
<p>Точные пути настраиваются в <code>ListingController</code>.</p>
</blockquote>
<hr>
<h2>5. Конфигурация</h2>
<p>Все значения (URL БД, порты, CORS, уровни логирования и&nbsp;т.д.) задаются в <code>src/main/resources/application.properties</code>. Пример шаблона сохранён как <code>application.properties.origin</code>.</p>
<hr>
<h2>6. Тестирование</h2>
<pre><code class="language-bash">./mvnw test
</code></pre>
<hr>
<h2>7. Расширение</h2>
<ul>
<li>
<p><strong>Новые типы недвижимости</strong>&nbsp;— добавить сущность в <code>models.property_for_sale</code>, DTO, валидатор и зарегистрировать в <code>ListingPropertyType</code>.</p>
</li>
<li>
<p><strong>Аутентификация</strong>&nbsp;— подключить JWT‑фильтр или OAuth&nbsp;2; текущая модель готова к расширению.</p>
</li>
<li>
<p><strong>Фронтенд</strong>&nbsp;— REST‑контракт отделён и легко потребляется SPA или мобильным клиентом.</p>
</li>
</ul>
<hr>
<h2>8. Полезные файлы</h2>
<ul>
<li>
<p><code>README.md</code>&nbsp;— краткая инструкция для разработчиков.</p>
</li>
<li>
<p><code>amplicode.xml</code>&nbsp;— настройка Amplicode‑генерации (создание экранов/CRUD).</p>
</li>
<li>
<p><code>.vscode/launch.json</code>&nbsp;— конфигурация отладки в VS&nbsp;Code.</p>
</li>
</ul>
<hr>
<h2>9. Лицензия и контакты</h2>
<p>Проект распространяется под лицензией, указанной в <code>LICENSE</code> (если файл отсутствует&nbsp;— добавьте). Вопросы и предложения&nbsp;— через Issues в репозитории или напрямую команде <strong>brigade1</strong>.</p></body></html><!--EndFragment-->
</body>
</html>