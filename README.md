
Trainer Management Page

This project is a single-page application developed using pure JavaScript. The main goal is to implement dynamic functionality for displaying, sorting, and filtering trainer cards.

Project Goal: To program the functionality of the trainer viewing page.

Core Functionality: Viewing trainer cards, a modal window with full information, sorting, and filtering of cards.

Implemented Features:

Trainer cards are created based on the data from the DATA variable and the #trainer-card template and are inserted into the .trainers-cards__container element.

The modal window is created based on the #modal-template upon clicking the "SHOW" button. Page scrolling is disabled while the modal window is active. Clicking the cross icon removes the modal window from the DOM.

Filtering is performed by Direction, Category, or both parameters simultaneously upon clicking the "SHOW" button. The page does not reload.

A preloader animation is displayed before loading and filtering the cards and is hidden after they are rendered.

The last sorting and filtering parameters are saved in localStorage and are applied automatically upon the next page load.


Trainer Management Page

Цей проект являє собою односторінковий додаток, розроблений на чистому JavaScript. Основна мета — реалізувати динамічний функціонал для відображення, сортування та фільтрації карток тренерів.

Мета проекту: Запрограмувати функціонал сторінки перегляду тренерів.

Основний функціонал: Перегляд карток тренерів, модальне вікно з повною інформацією, сортування та фільтрація карток.

Реалізований функціонал:
1. Картки тренерів створюються на основі даних зі змінної DATA та шаблону #trainer-card і вставляються в елемент .trainers-cards__container.
2. Модальне вікно створюється на основі #modal-template при кліку на кнопку ПОКАЗАТИ. Забороняється скрол сторінки, поки модальне вікно активне. Клік по хрестику видаляє модальне вікно з DOM.
3. Фільтрація відбувається за Напрямом, Категорією або за обома параметрами одночасно при натисканні кнопки ПОКАЗАТИ. Сторінка не перезавантажується.
4. Анімація прелоадера відображається перед завантаженням та фільтрацією карток і приховується після їх відображення.
5. Параметри останнього сортування та фільтрації зберігаються в localStorage та застосовуються автоматично при наступному завантаженні сторінки.

