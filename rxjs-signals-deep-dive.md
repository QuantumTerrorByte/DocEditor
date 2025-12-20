# RxJS и Signals: Глубокое погружение

## Зачем вообще нужна реактивность?

### Проблема: Императивный код становится сложным

```typescript
// ❌ Императивный подход - быстро превращается в спагетти
let firstName = 'Иван';
let lastName = 'Петров';
let fullName = firstName + ' ' + lastName;

// При изменении firstName нужно ВРУЧНУЮ обновить fullName
firstName = 'Сергей';
// fullName всё ещё 'Иван Петров' - БАГ!
fullName = firstName + ' ' + lastName; // Нужно не забыть!

// А если fullName используется в 10 местах?
// А если есть ещё displayName, greeting, emailSignature?
// Легко забыть обновить что-то - источник багов
```

### Решение: Реактивность

```typescript
// ✅ Реактивный подход - автоматическая синхронизация
const firstName = signal('Иван');
const lastName = signal('Петров');
const fullName = computed(() => firstName() + ' ' + lastName());

firstName.set('Сергей');
console.log(fullName()); // 'Сергей Петров' - автоматически!
```

**Реактивность = данные автоматически обновляются при изменении зависимостей**

---

## Часть 1: RxJS — Реактивные потоки

### Зачем создали RxJS?

**Проблема #1: Callback Hell**

```typescript
// ❌ Без RxJS - вложенные колбэки
getUser(userId, (user) => {
  getOrders(user.id, (orders) => {
    getOrderDetails(orders[0].id, (details) => {
      getShippingInfo(details.shippingId, (shipping) => {
        // 4 уровня вложенности... и это только начало
        render(user, orders, details, shipping);
      }, handleError);
    }, handleError);
  }, handleError);
}, handleError);
```

```typescript
// ✅ С RxJS - плоская цепочка
getUser(userId).pipe(
  switchMap(user => getOrders(user.id)),
  switchMap(orders => getOrderDetails(orders[0].id)),
  switchMap(details => getShippingInfo(details.shippingId)),
  catchError(handleError)
).subscribe(data => render(data));
```

**Проблема #2: Сложные асинхронные сценарии**

```typescript
// Как реализовать БЕЗ RxJS:
// - Поиск с задержкой 300мс после ввода
// - Игнорировать если текст не изменился
// - Отменять предыдущий запрос при новом вводе
// - Повторить 3 раза при ошибке
// - Показать лоадер во время запроса

// Это ДЕСЯТКИ строк кода с setTimeout, флагами, AbortController...
```

```typescript
// ✅ С RxJS - декларативно и понятно
fromEvent(input, 'input').pipe(
  map(e => e.target.value),
  debounceTime(300),           // Ждём 300мс
  distinctUntilChanged(),       // Игнорируем дубликаты
  tap(() => showLoader()),
  switchMap(query =>            // Отменяем предыдущий запрос
    http.get(`/search?q=${query}`).pipe(
      retry(3)                  // Повтор при ошибке
    )
  ),
  tap(() => hideLoader())
).subscribe(results => render(results));
```

---

### Ключевая концепция: Observable — поток данных во времени

```
Обычное значение:     42
                      ↓
                   один момент времени

Observable:           42 ----→ 17 ----→ 8 ----→ 53 ----→ ...
                      ↓        ↓        ↓        ↓
                   время течёт, значения появляются
```

**Зачем поток, а не просто значение?**

| Источник данных | Это поток? | Пример |
|-----------------|------------|--------|
| Клики пользователя | ✅ Да | click, click, click... |
| Ввод в поле | ✅ Да | 'a', 'ab', 'abc'... |
| WebSocket сообщения | ✅ Да | msg1, msg2, msg3... |
| HTTP ответ | ⚠️ Один элемент | { data: ... } |
| Таймер/интервал | ✅ Да | 0, 1, 2, 3... |
| Состояние формы | ✅ Да | valid, invalid, valid... |

---

### Зачем нужны разные типы Subject?

#### Subject — базовый "ретранслятор"

```typescript
// ЗАЧЕМ: Когда нужно вручную отправлять значения в поток
// И иметь несколько подписчиков

const notifications$ = new Subject<string>();

// Подписчик 1 (UI компонент)
notifications$.subscribe(msg => showToast(msg));

// Подписчик 2 (логирование)
notifications$.subscribe(msg => console.log('LOG:', msg));

// Откуда-то из кода отправляем уведомление
notifications$.next('Заказ создан!');
// Оба подписчика получат сообщение
```

**Проблема Subject:** Новый подписчик не получит предыдущие значения

```typescript
const subject = new Subject<number>();
subject.next(1);
subject.next(2);

subject.subscribe(v => console.log(v)); // Подписались ПОСЛЕ
subject.next(3);
// Выведет только: 3
// Значения 1 и 2 потеряны!
```

#### BehaviorSubject — "помнит последнее значение"

```typescript
// ЗАЧЕМ: Когда нужно ТЕКУЩЕЕ состояние
// Новый подписчик сразу получит актуальное значение

const currentUser$ = new BehaviorSubject<User | null>(null);

// Где-то произошёл логин
currentUser$.next({ id: 1, name: 'Иван' });

// Новый компонент подписывается ПОЗЖЕ
currentUser$.subscribe(user => {
  console.log('Текущий пользователь:', user);
});
// Сразу выведет: { id: 1, name: 'Иван' }

// Можно получить значение синхронно
console.log(currentUser$.getValue()); // { id: 1, name: 'Иван' }
```

**Типичные применения BehaviorSubject:**
- Текущий пользователь
- Состояние авторизации
- Выбранный элемент
- Настройки/конфигурация
- Тема оформления (светлая/тёмная)

#### ReplaySubject — "помнит N последних значений"

```typescript
// ЗАЧЕМ: Когда нужна ИСТОРИЯ значений
// Например: лента уведомлений, лог действий

const activityLog$ = new ReplaySubject<string>(5); // Буфер на 5

activityLog$.next('Вход в систему');
activityLog$.next('Открыл документ');
activityLog$.next('Редактировал');
activityLog$.next('Сохранил');
activityLog$.next('Вышел');

// Новый подписчик получит ВСЕ 5 последних событий
activityLog$.subscribe(event => console.log(event));
```

#### AsyncSubject — "только финальное значение"

```typescript
// ЗАЧЕМ: Когда важен только РЕЗУЛЬТАТ, не промежуточные значения
// Например: результат длительного вычисления

const calculation$ = new AsyncSubject<number>();

calculation$.next(10);  // Игнорируется
calculation$.next(20);  // Игнорируется
calculation$.next(30);  // Это будет результат
calculation$.complete(); // Только после complete()!

calculation$.subscribe(v => console.log(v)); // 30
```

---

### Зачем столько операторов? Разбираем ключевые

#### map vs switchMap vs mergeMap vs concatMap

**Это САМЫЙ частый вопрос!**

```typescript
// map - просто преобразует значение
of(1, 2, 3).pipe(
  map(x => x * 10)
).subscribe(console.log);
// 10, 20, 30
```

**Но что если map возвращает Observable?**

```typescript
// ❌ Проблема: Observable внутри Observable
of(1, 2, 3).pipe(
  map(id => http.get(`/user/${id}`)) // Возвращает Observable!
).subscribe(console.log);
// Выведет: Observable, Observable, Observable
// А не данные пользователей!
```

**Решение: "плоские" операторы (flattening operators)**

```typescript
// switchMap - ОТМЕНЯЕТ предыдущий, берёт новый
// ЗАЧЕМ: Поиск, автокомплит - нас интересует только последний запрос

fromEvent(input, 'input').pipe(
  switchMap(e => http.get(`/search?q=${e.target.value}`))
  // Если пользователь печатает быстро:
  // Запрос на "a" - ОТМЕНЁН
  // Запрос на "ab" - ОТМЕНЁН  
  // Запрос на "abc" - выполняется
).subscribe(results => show(results));
```

```typescript
// mergeMap - выполняет ВСЕ параллельно
// ЗАЧЕМ: Когда нужны ВСЕ результаты, порядок не важен

of(1, 2, 3).pipe(
  mergeMap(id => http.get(`/user/${id}`))
  // Все 3 запроса выполняются ОДНОВРЕМЕННО
  // Результаты приходят в порядке завершения
).subscribe(user => addToList(user));
```

```typescript
// concatMap - выполняет ПОСЛЕДОВАТЕЛЬНО
// ЗАЧЕМ: Когда важен порядок или зависимость

of('create', 'update', 'delete').pipe(
  concatMap(action => http.post(`/api/${action}`))
  // Запросы выполняются СТРОГО по очереди
  // update начнётся только после завершения create
).subscribe();
```

```typescript
// exhaustMap - ИГНОРИРУЕТ новые, пока текущий не завершится
// ЗАЧЕМ: Защита от двойного клика на кнопке

fromEvent(submitBtn, 'click').pipe(
  exhaustMap(() => http.post('/api/order'))
  // Клик - запрос начался
  // Клик - ИГНОРИРУЕТСЯ (запрос ещё выполняется)
  // Клик - ИГНОРИРУЕТСЯ
  // Запрос завершился
  // Клик - новый запрос
).subscribe();
```

**Визуальное сравнение:**

```
Входящие события:    --1--2--3--4--5-->

switchMap:           --1--2--3--4--5-->  (только последний активен)
                        X  X  X  X  ✓

mergeMap:            --1--2--3--4--5-->  (все параллельно)
                        ✓  ✓  ✓  ✓  ✓

concatMap:           --1--->2--->3--->4--->5-->  (по очереди)
                        ✓    ✓    ✓    ✓    ✓

exhaustMap:          --1------->2------->  (новые игнорируются)
                        ✓  X  X     ✓  X
```

---

#### debounceTime vs throttleTime vs auditTime

```typescript
// debounceTime - ждёт ПАУЗУ в событиях
// ЗАЧЕМ: Поиск - не отправлять запрос на каждую букву

fromEvent(input, 'input').pipe(
  debounceTime(300)
  // Пользователь печатает: h-e-l-l-o
  // Событие сработает через 300мс ПОСЛЕ последней буквы
).subscribe();

// Временная шкала:
// События: -h-e-l-l-o------------>
// Выход:   ----------------o----->  (только после паузы)
```

```typescript
// throttleTime - пропускает первое, игнорирует остальные в окне
// ЗАЧЕМ: Скролл, ресайз - не перегружать обработчик

fromEvent(window, 'scroll').pipe(
  throttleTime(100)
  // Максимум 10 событий в секунду
).subscribe(() => updateScrollPosition());

// Временная шкала:
// События: -1-2-3-4-5-6-7-8-9--->
// Выход:   -1-----4-----7------->  (первое в каждом окне)
```

```typescript
// auditTime - пропускает последнее в окне
// ЗАЧЕМ: Когда нужно последнее значение за период

fromEvent(slider, 'input').pipe(
  auditTime(100)
).subscribe(value => updatePreview(value));

// Временная шкала:
// События: -1-2-3-4-5-6-7-8-9--->
// Выход:   -----3-----6-----9-->  (последнее в каждом окне)
```

---

#### combineLatest vs forkJoin vs zip vs merge

```typescript
// combineLatest - последние значения ОТ КАЖДОГО при любом изменении
// ЗАЧЕМ: Форма с несколькими полями, фильтры

const name$ = new BehaviorSubject('');
const age$ = new BehaviorSubject(0);
const city$ = new BehaviorSubject('');

combineLatest([name$, age$, city$]).pipe(
  map(([name, age, city]) => ({ name, age, city }))
).subscribe(filters => search(filters));

// name$ эмитит 'Иван' -> { name: 'Иван', age: 0, city: '' }
// age$ эмитит 25      -> { name: 'Иван', age: 25, city: '' }
// city$ эмитит 'МСК'  -> { name: 'Иван', age: 25, city: 'МСК' }
```

```typescript
// forkJoin - ждёт ЗАВЕРШЕНИЯ всех
// ЗАЧЕМ: Загрузить несколько ресурсов перед отображением страницы

forkJoin({
  user: http.get('/api/user'),
  settings: http.get('/api/settings'),
  permissions: http.get('/api/permissions')
}).subscribe(({ user, settings, permissions }) => {
  // Все три запроса завершились
  initializePage(user, settings, permissions);
});

// Если ЛЮБОЙ запрос упадёт - весь forkJoin упадёт!
```

```typescript
// zip - объединяет попарно (1-й с 1-м, 2-й со 2-м)
// ЗАЧЕМ: Синхронизация двух потоков

const questions$ = from(['Как дела?', 'Что нового?', 'Как погода?']);
const answers$ = from(['Хорошо', 'Ничего', 'Солнечно']);

zip(questions$, answers$).subscribe(([q, a]) => {
  console.log(`Q: ${q} A: ${a}`);
});
// Q: Как дела? A: Хорошо
// Q: Что нового? A: Ничего
// Q: Как погода? A: Солнечно
```

```typescript
// merge - объединяет в один поток (все события)
// ЗАЧЕМ: Реагировать на события из разных источников одинаково

const click$ = fromEvent(button, 'click');
const enter$ = fromEvent(input, 'keydown').pipe(
  filter(e => e.key === 'Enter')
);

merge(click$, enter$).subscribe(() => {
  submitForm(); // И клик, и Enter вызывают отправку
});
```

---

### Зачем нужна отписка? (Критически важно!)

```typescript
// ❌ УТЕЧКА ПАМЯТИ - Observable продолжает работать!
export class LeakyComponent {
  ngOnInit() {
    interval(1000).subscribe(i => {
      console.log(i); // Будет работать ВЕЧНО
      this.counter = i;
    });
  }
  // Компонент уничтожен, но interval продолжает работать
  // Память не освобождается, консоль спамится
}
```

**Способы отписки:**

```typescript
// Способ 1: Ручная отписка
export class ManualUnsubscribe implements OnDestroy {
  private subscription: Subscription;
  
  ngOnInit() {
    this.subscription = interval(1000).subscribe(i => this.counter = i);
  }
  
  ngOnDestroy() {
    this.subscription.unsubscribe();
  }
}

// Способ 2: takeUntil (рекомендуется)
export class TakeUntilPattern implements OnDestroy {
  private destroy$ = new Subject<void>();
  
  ngOnInit() {
    interval(1000).pipe(
      takeUntil(this.destroy$)
    ).subscribe(i => this.counter = i);
    
    // Можно подписаться на много Observable
    this.data$.pipe(takeUntil(this.destroy$)).subscribe(...);
    this.user$.pipe(takeUntil(this.destroy$)).subscribe(...);
  }
  
  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }
}

// Способ 3: async pipe (лучший для шаблонов)
@Component({
  template: `{{ counter$ | async }}`
})
export class AsyncPipeComponent {
  counter$ = interval(1000);
  // Angular автоматически отпишется при уничтожении компонента!
}

// Способ 4: take / first (для конечных потоков)
http.get('/api/data').pipe(
  first() // Автоматически отпишется после первого значения
).subscribe(data => this.data = data);
```

---

## Часть 2: Signals — Реактивные значения

### Зачем создали Signals, если есть RxJS?

**Проблема #1: RxJS избыточен для простого состояния**

```typescript
// Просто хотим хранить счётчик в компоненте
// RxJS решение - много бойлерплейта:

export class CounterComponent implements OnDestroy {
  private countSubject = new BehaviorSubject(0);
  count$ = this.countSubject.asObservable();
  private destroy$ = new Subject<void>();
  
  increment() {
    this.countSubject.next(this.countSubject.getValue() + 1);
  }
  
  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }
}

// Signals решение - просто и понятно:
export class CounterComponent {
  count = signal(0);
  
  increment() {
    this.count.update(v => v + 1);
  }
  // Отписка не нужна!
}
```

**Проблема #2: Zone.js и производительность**

```typescript
// Как Angular узнаёт, что нужно перерисовать компонент?
// До Signals: Zone.js перехватывает ВСЕ асинхронные операции

button.addEventListener('click', () => {
  this.count++;
});
// Zone.js: "О, был клик! Проверю ВСЕ компоненты на изменения"
// Это называется Change Detection - может быть медленным

// С Signals: Angular точно знает ЧТО изменилось
this.count.set(this.count() + 1);
// Angular: "Изменился signal 'count'. Обновлю только компоненты,
// которые его используют"
```

**Проблема #3: "Глитчи" (glitches) в RxJS**

```typescript
// "Глитч" - промежуточное несогласованное состояние

const a$ = new BehaviorSubject(1);
const b$ = new BehaviorSubject(2);
const sum$ = combineLatest([a$, b$]).pipe(map(([a, b]) => a + b));

sum$.subscribe(sum => console.log('Сумма:', sum));
// Сумма: 3 (1 + 2)

// Хотим установить a=10, b=20 одновременно
a$.next(10);
// Сумма: 12 (10 + 2) ← ГЛИТЧ! Промежуточное неверное значение!
b$.next(20);
// Сумма: 30 (10 + 20) ← Теперь правильно

// Signals - глитч-фри
const a = signal(1);
const b = signal(2);
const sum = computed(() => a() + b());

console.log(sum()); // 3

a.set(10);
b.set(20);
console.log(sum()); // 30 - сразу правильное значение, без промежуточного 12
```

---

### Как работают Signals под капотом?

#### Push vs Pull модели

```
RxJS (Push): Источник ПРОТАЛКИВАЕТ данные подписчикам
             
             Observable ──push──> Subscriber
                        ──push──> Subscriber
                        ──push──> Subscriber
             
             "Эй, у меня новое значение! Держите!"

Signals (Pull): Потребитель ЗАПРАШИВАЕТ данные когда нужно

             Consumer ──pull──> Signal
                      <──value──
             
             "Мне нужно значение" -> "Вот оно"
```

**Почему Pull лучше для UI?**

```typescript
// Push (RxJS): Значение обновляется -> UI перерисовывается СРАЗУ
// Даже если UI не видим или не нужен в данный момент

// Pull (Signals): UI запрашивает значение при рендере
// Если компонент не рендерится - вычисление не происходит

const expensiveComputed = computed(() => {
  return heavyCalculation(data()); // Вызовется только при чтении!
});

// Если никто не вызывает expensiveComputed() - вычисление НЕ происходит
```

#### Граф зависимостей

```typescript
const firstName = signal('Иван');
const lastName = signal('Петров');
const fullName = computed(() => `${firstName()} ${lastName()}`);
const greeting = computed(() => `Привет, ${fullName()}!`);

// Angular строит граф:
//
//   firstName ──┐
//               ├──> fullName ──> greeting
//   lastName ───┘
//
// При изменении firstName:
// 1. firstName помечается как "dirty"
// 2. fullName помечается как "dirty" (зависит от firstName)
// 3. greeting помечается как "dirty" (зависит от fullName)
// 4. При следующем чтении - пересчёт только нужного
```

---

### signal() — базовый строительный блок

```typescript
import { signal } from '@angular/core';

// ЗАЧЕМ: Хранение изменяемого состояния

// Создание с начальным значением (обязательно!)
const count = signal(0);
const user = signal<User | null>(null);
const items = signal<string[]>([]);

// Чтение значения (вызываем как функцию)
console.log(count());      // 0
console.log(user());       // null
console.log(items());      // []

// Запись нового значения
count.set(5);              // Заменить значение
count.update(v => v + 1);  // Обновить на основе текущего

// Для объектов/массивов - mutate (изменение на месте)
items.mutate(arr => arr.push('новый'));
// Эквивалентно: items.set([...items(), 'новый'])
// Но без создания нового массива
```

**Важно: Signals сравнивают по ссылке!**

```typescript
const user = signal({ name: 'Иван' });

// ❌ Это НЕ вызовет обновление!
user().name = 'Сергей';
// Signal не знает об изменении - ссылка та же

// ✅ Правильно: создать новый объект
user.set({ ...user(), name: 'Сергей' });

// ✅ Или использовать mutate (пометит как изменённый)
user.mutate(u => u.name = 'Сергей');
```

---

### computed() — вычисляемые значения

```typescript
import { signal, computed } from '@angular/core';

// ЗАЧЕМ: Производные значения, которые автоматически обновляются

const price = signal(100);
const quantity = signal(2);
const discount = signal(10); // процентов

// Вычисляемые значения
const subtotal = computed(() => price() * quantity());
const discountAmount = computed(() => subtotal() * discount() / 100);
const total = computed(() => subtotal() - discountAmount());

console.log(total()); // 180

quantity.set(3);
console.log(total()); // 270 - автоматически пересчиталось!
```

**Ленивые вычисления:**

```typescript
const data = signal([1, 2, 3, 4, 5]);

const processed = computed(() => {
  console.log('Вычисление!');
  return data().map(x => x * 2).filter(x => x > 5);
});

// "Вычисление!" НЕ выведется - никто не читал processed

console.log(processed()); // "Вычисление!" -> [6, 8, 10]
console.log(processed()); // Без лога - значение закэшировано!

data.set([1, 2, 3, 4, 5, 6]);
// Пометилось как "dirty", но не пересчиталось

console.log(processed()); // "Вычисление!" -> [6, 8, 10, 12]
```

**Computed только для чтения:**

```typescript
const count = signal(0);
const doubled = computed(() => count() * 2);

doubled.set(10); // ❌ ОШИБКА! computed только для чтения
// Нужно изменить исходный signal
count.set(5); // doubled() станет 10
```

---

### effect() — побочные эффекты

```typescript
import { signal, effect } from '@angular/core';

// ЗАЧЕМ: Реакция на изменения (логирование, localStorage, API)

const theme = signal<'light' | 'dark'>('light');

// Эффект выполняется при создании и при изменении зависимостей
effect(() => {
  document.body.className = theme();
  localStorage.setItem('theme', theme());
  console.log('Тема изменена на:', theme());
});

// Сразу выполнится: "Тема изменена на: light"

theme.set('dark');
// Выполнится: "Тема изменена на: dark"
```

**Когда использовать effect:**

```typescript
// ✅ Хорошо: Синхронизация с внешним миром
effect(() => {
  localStorage.setItem('cart', JSON.stringify(cart()));
});

// ✅ Хорошо: Логирование/аналитика
effect(() => {
  analytics.track('page_view', { page: currentPage() });
});

// ✅ Хорошо: Интеграция с не-Angular кодом
effect(() => {
  thirdPartyChart.updateData(chartData());
});

// ❌ Плохо: Вычисление производных значений
effect(() => {
  fullName.set(`${firstName()} ${lastName()}`); // Используй computed!
});

// ❌ Плохо: Бесконечный цикл
effect(() => {
  count.set(count() + 1); // БЕСКОНЕЧНЫЙ ЦИКЛ!
});
```

**Очистка эффектов:**

```typescript
effect((onCleanup) => {
  const subscription = someExternalService.subscribe(data());
  
  // Вызовется перед следующим выполнением эффекта
  // и при уничтожении
  onCleanup(() => {
    subscription.unsubscribe();
  });
});
```

---

### Signals в компонентах Angular

```typescript
@Component({
  selector: 'app-todo-list',
  template: `
    <h2>Задачи ({{ pendingCount() }} осталось)</h2>
    
    <input #newTodo placeholder="Новая задача">
    <button (click)="addTodo(newTodo.value); newTodo.value = ''">
      Добавить
    </button>
    
    <div>
      <label>
        <input type="checkbox" 
               [checked]="showCompleted()" 
               (change)="showCompleted.set($any($event.target).checked)">
        Показать выполненные
      </label>
    </div>
    
    <ul>
      @for (todo of filteredTodos(); track todo.id) {
        <li [class.completed]="todo.completed">
          <input type="checkbox" 
                 [checked]="todo.completed"
                 (change)="toggleTodo(todo.id)">
          {{ todo.text }}
          <button (click)="deleteTodo(todo.id)">×</button>
        </li>
      }
    </ul>
    
    @if (filteredTodos().length === 0) {
      <p>Нет задач</p>
    }
  `
})
export class TodoListComponent {
  // Состояние
  todos = signal<Todo[]>([]);
  showCompleted = signal(true);
  
  // Вычисляемые значения
  filteredTodos = computed(() => {
    const all = this.todos();
    return this.showCompleted() 
      ? all 
      : all.filter(t => !t.completed);
  });
  
  pendingCount = computed(() => 
    this.todos().filter(t => !t.completed).length
  );
  
  // Действия
  addTodo(text: string) {
    if (!text.trim()) return;
    this.todos.mutate(todos => {
      todos.push({ 
        id: Date.now(), 
        text: text.trim(), 
        completed: false 
      });
    });
  }
  
  toggleTodo(id: number) {
    this.todos.mutate(todos => {
      const todo = todos.find(t => t.id === id);
      if (todo) todo.completed = !todo.completed;
    });
  }
  
  deleteTodo(id: number) {
    this.todos.update(todos => todos.filter(t => t.id !== id));
  }
}
```

---

## Часть 3: Когда что использовать?

### Матрица принятия решений

```
                          Простое        Сложное
                          состояние      async
                             │              │
                             ▼              ▼
                         ┌───────┐     ┌───────┐
Синхронное ────────────► │SIGNALS│     │ RxJS  │
                         └───────┘     │   +   │
                                       │SIGNALS│
                                       └───────┘
                             │              │
                             ▼              ▼
                         ┌───────┐     ┌───────┐
Асинхронное ───────────► │ RxJS  │     │ RxJS  │
(HTTP, WS, события)      │   →   │     └───────┘
                         │SIGNALS│
                         └───────┘
```

### Signals: Идеальные случаи

| Сценарий | Почему Signals |
|----------|----------------|
| Состояние формы | Синхронное, локальное состояние |
| UI флаги (isOpen, isLoading) | Простые булевы значения |
| Выбранный элемент | Одно значение |
| Счётчики | Простые числа |
| Фильтры и сортировка | computed отлично подходит |
| Локальное состояние компонента | Не нужна отписка |

```typescript
// ✅ Отличное применение Signals
@Component({...})
export class ProductListComponent {
  products = signal<Product[]>([]);
  searchTerm = signal('');
  sortBy = signal<'name' | 'price'>('name');
  sortOrder = signal<'asc' | 'desc'>('asc');
  
  filteredProducts = computed(() => {
    let result = this.products()
      .filter(p => p.name.includes(this.searchTerm()));
    
    return result.sort((a, b) => {
      const order = this.sortOrder() === 'asc' ? 1 : -1;
      return this.sortBy() === 'name'
        ? a.name.localeCompare(b.name) * order
        : (a.price - b.price) * order;
    });
  });
}
```

### RxJS: Идеальные случаи

| Сценарий | Почему RxJS | Ключевые операторы |
|----------|-------------|-------------------|
| HTTP запросы | Отмена, retry, кэширование | switchMap, retry, shareReplay |
| WebSocket | Потоковые данные | webSocket, retryWhen |
| Автокомплит/поиск | debounce, отмена запросов | debounceTime, switchMap |
| Drag & drop | Сложная логика событий | fromEvent, takeUntil |
| Комплексные формы | Асинхронная валидация | combineLatest, switchMap |
| Polling | Периодические запросы | interval, switchMap |
| Отмена операций | takeUntil паттерн | takeUntil, Subject |

```typescript
// ✅ Отличное применение RxJS
@Component({...})
export class SearchComponent {
  private searchInput = new Subject<string>();
  
  results$ = this.searchInput.pipe(
    debounceTime(300),
    distinctUntilChanged(),
    filter(term => term.length >= 3),
    switchMap(term => 
      this.searchService.search(term).pipe(
        retry(2),
        catchError(() => of([]))
      )
    ),
    shareReplay(1)
  );
  
  onSearch(term: string) {
    this.searchInput.next(term);
  }
}
```

### Комбинация: Лучшее из двух миров

```typescript
@Component({...})
export class DashboardComponent {
  // Signals для UI состояния
  selectedTab = signal<'overview' | 'details' | 'settings'>('overview');
  isLoading = signal(false);
  error = signal<string | null>(null);
  
  // RxJS для сложных async операций → Signal для использования в шаблоне
  stats = toSignal(
    interval(30000).pipe( // Обновление каждые 30 сек
      startWith(0),
      switchMap(() => this.dashboardService.getStats()),
      retry(3),
      catchError(err => {
        this.error.set('Не удалось загрузить статистику');
        return of(null);
      })
    ),
    { initialValue: null }
  );
  
  // Computed на основе Signal из RxJS
  totalRevenue = computed(() => 
    this.stats()?.revenue.reduce((sum, r) => sum + r.amount, 0) ?? 0
  );
  
  // Signal → Observable когда нужны RxJS операторы
  private selectedTab$ = toObservable(this.selectedTab);
  
  tabContent = toSignal(
    this.selectedTab$.pipe(
      switchMap(tab => this.loadTabContent(tab))
    ),
    { initialValue: null }
  );
}
```

---

## Итоговая шпаргалка

### RxJS

```typescript
// Создание
of(1, 2, 3)                    // Из значений
from([1, 2, 3])                // Из массива/Promise
fromEvent(el, 'click')         // Из DOM события
interval(1000)                 // Таймер
new Subject()                  // Мультикаст
new BehaviorSubject(initial)   // С начальным значением

// Трансформация
.pipe(map(x => x * 2))
.pipe(switchMap(x => fetch(x)))
.pipe(mergeMap(x => fetch(x)))

// Фильтрация
.pipe(filter(x => x > 5))
.pipe(debounceTime(300))
.pipe(distinctUntilChanged())
.pipe(take(5))
.pipe(takeUntil(destroy$))

// Комбинирование
combineLatest([a$, b$])
forkJoin([a$, b$])
merge(a$, b$)

// Обработка ошибок
.pipe(catchError(e => of(fallback)))
.pipe(retry(3))

// Подписка
.subscribe(value => ...)
.subscribe({ next, error, complete })
```

### Signals

```typescript
// Создание
signal(initialValue)           // Обычный сигнал
computed(() => a() + b())      // Вычисляемый
effect(() => console.log(x())) // Побочный эффект

// Чтение
const value = mySignal();

// Запись
mySignal.set(newValue);
mySignal.update(v => v + 1);
mySignal.mutate(arr => arr.push(item));

// Конвертация
toSignal(observable$)          // Observable → Signal
toObservable(signal)           // Signal → Observable
```

### Вопрос → Ответ

| Вопрос | Ответ |
|--------|-------|
| Нужно хранить состояние UI? | Signal |
| Нужны производные значения? | computed() |
| Нужен debounce? | RxJS |
| Нужна отмена запроса? | RxJS (switchMap) |
| Нужен retry при ошибке? | RxJS |
| Нужен WebSocket? | RxJS |
| Нужен простой HTTP? | RxJS → toSignal |
| Нужна синхронизация с localStorage? | effect() |
| Нужно объединить несколько источников? | combineLatest / computed |

---

## Заключение

**RxJS** — мощный инструмент для сложных асинхронных сценариев. Требует обучения, но даёт полный контроль над потоками данных.

**Signals** — простой и эффективный способ управления состоянием. Интуитивно понятен, производителен, не требует отписки.

**Вместе** они покрывают все потребности современного Angular приложения:
- Signals для состояния компонентов
- RxJS для сложной async логики
- toSignal/toObservable для интеграции

**Правило:** Начинайте с Signals. Переходите к RxJS когда нужны его операторы.
