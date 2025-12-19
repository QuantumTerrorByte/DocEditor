# RxJS vs Signals: Подробное сравнение

## Оглавление
- [RxJS (Reactive Extensions for JavaScript)](#rxjs-reactive-extensions-for-javascript)
- [Signals (Сигналы)](#signals-сигналы)
- [Сравнительная таблица](#сравнительная-таблица)
- [Прямое сравнение на примерах](#прямое-сравнение-на-примерах)
- [Когда использовать что?](#когда-использовать-что)
- [Интеграция RxJS и Signals в Angular](#интеграция-rxjs-и-signals-в-angular)

---

## RxJS (Reactive Extensions for JavaScript)

RxJS — это библиотека для реактивного программирования, основанная на **Observable** (наблюдаемых потоках данных). Она позволяет работать с асинхронными событиями как с коллекциями.

### Основные концепции RxJS

#### 1. Observable (Наблюдаемый поток)

```typescript
import { Observable, of, from, interval } from 'rxjs';

// Создание Observable
const observable$ = new Observable(subscriber => {
  subscriber.next(1);
  subscriber.next(2);
  subscriber.next(3);
  subscriber.complete();
});

// Подписка на Observable
observable$.subscribe({
  next: value => console.log('Получено:', value),
  error: err => console.error('Ошибка:', err),
  complete: () => console.log('Завершено')
});
```

#### 2. Операторы (Operators)

```typescript
import { of } from 'rxjs';
import { map, filter, tap, switchMap, debounceTime } from 'rxjs/operators';

// Пример цепочки операторов
of(1, 2, 3, 4, 5).pipe(
  filter(x => x % 2 === 0),      // Фильтруем четные: 2, 4
  map(x => x * 10),               // Умножаем на 10: 20, 40
  tap(x => console.log('Debug:', x))
).subscribe(result => console.log(result));
// Вывод: 20, 40
```

#### 3. Subject (Субъект)

```typescript
import { Subject, BehaviorSubject, ReplaySubject } from 'rxjs';

// Subject - мультикаст Observable
const subject = new Subject<number>();
subject.subscribe(v => console.log('Подписчик A:', v));
subject.next(1);
subject.subscribe(v => console.log('Подписчик B:', v));
subject.next(2);
// A: 1, A: 2, B: 2

// BehaviorSubject - хранит последнее значение
const behavior$ = new BehaviorSubject<number>(0); // начальное значение
behavior$.subscribe(v => console.log('Текущее:', v)); // сразу получит 0
behavior$.next(1);

// ReplaySubject - воспроизводит N последних значений
const replay$ = new ReplaySubject<number>(2); // буфер на 2 значения
replay$.next(1);
replay$.next(2);
replay$.next(3);
replay$.subscribe(v => console.log('Replay:', v)); // получит 2, 3
```

#### 4. Практический пример: Поиск с debounce

```typescript
import { fromEvent } from 'rxjs';
import { debounceTime, distinctUntilChanged, map, switchMap } from 'rxjs/operators';

const searchInput = document.getElementById('search');

fromEvent(searchInput, 'input').pipe(
  map(event => (event.target as HTMLInputElement).value),
  debounceTime(300),           // Ждем 300мс после последнего ввода
  distinctUntilChanged(),       // Игнорируем если значение не изменилось
  switchMap(query => fetch(`/api/search?q=${query}`).then(r => r.json()))
).subscribe(results => {
  console.log('Результаты поиска:', results);
});
```

### Основные операторы RxJS

#### Создание (Creation)
| Оператор | Описание | Пример |
|----------|----------|--------|
| `of()` | Создает Observable из значений | `of(1, 2, 3)` |
| `from()` | Из массива/Promise/итератора | `from([1, 2, 3])` |
| `interval()` | Эмитит числа через интервал | `interval(1000)` |
| `fromEvent()` | Из DOM событий | `fromEvent(btn, 'click')` |
| `timer()` | Задержка + опционально интервал | `timer(1000, 500)` |

#### Трансформация (Transformation)
| Оператор | Описание | Пример |
|----------|----------|--------|
| `map()` | Преобразует каждое значение | `map(x => x * 2)` |
| `switchMap()` | Переключается на новый Observable | `switchMap(id => getUser(id))` |
| `mergeMap()` | Объединяет все внутренние Observable | `mergeMap(id => getUser(id))` |
| `concatMap()` | Последовательно обрабатывает | `concatMap(id => getUser(id))` |
| `scan()` | Аккумулятор (как reduce) | `scan((acc, v) => acc + v, 0)` |

#### Фильтрация (Filtering)
| Оператор | Описание | Пример |
|----------|----------|--------|
| `filter()` | Фильтрует по условию | `filter(x => x > 5)` |
| `take()` | Берет первые N значений | `take(5)` |
| `takeUntil()` | Берет до сигнала | `takeUntil(destroy$)` |
| `debounceTime()` | Задержка после последнего | `debounceTime(300)` |
| `distinctUntilChanged()` | Только уникальные подряд | `distinctUntilChanged()` |
| `first()` | Только первое значение | `first()` |
| `skip()` | Пропускает первые N | `skip(2)` |

#### Комбинирование (Combination)
| Оператор | Описание | Пример |
|----------|----------|--------|
| `combineLatest()` | Последние значения всех | `combineLatest([a$, b$])` |
| `merge()` | Объединяет потоки | `merge(a$, b$)` |
| `forkJoin()` | Ждет завершения всех | `forkJoin([a$, b$])` |
| `withLatestFrom()` | С последним из другого | `withLatestFrom(other$)` |
| `zip()` | Попарно объединяет | `zip(a$, b$)` |

#### Обработка ошибок (Error Handling)
| Оператор | Описание | Пример |
|----------|----------|--------|
| `catchError()` | Перехватывает ошибку | `catchError(err => of(null))` |
| `retry()` | Повторяет при ошибке | `retry(3)` |
| `retryWhen()` | Условный повтор | `retryWhen(errors => errors.pipe(delay(1000)))` |

#### Утилиты (Utility)
| Оператор | Описание | Пример |
|----------|----------|--------|
| `tap()` | Побочные эффекты | `tap(x => console.log(x))` |
| `delay()` | Задержка эмиссии | `delay(1000)` |
| `finalize()` | При завершении/ошибке | `finalize(() => cleanup())` |
| `share()` | Мультикаст | `share()` |
| `shareReplay()` | Мультикаст + буфер | `shareReplay(1)` |

---

## Signals (Сигналы)

Signals — это примитив реактивного программирования, появившийся в Angular 16+ (также есть в Solid.js, Preact и др.). Сигналы представляют собой **синхронные реактивные значения**.

### Основные концепции Signals (Angular)

#### 1. Базовый Signal

```typescript
import { signal, computed, effect } from '@angular/core';

// Создание сигнала с начальным значением
const count = signal(0);

// Чтение значения
console.log(count()); // 0

// Изменение значения
count.set(5);         // установить новое значение
count.update(v => v + 1); // обновить на основе текущего
```

#### 2. Computed Signal (Вычисляемый сигнал)

```typescript
const firstName = signal('Иван');
const lastName = signal('Петров');

// Автоматически пересчитывается при изменении зависимостей
const fullName = computed(() => `${firstName()} ${lastName()}`);

console.log(fullName()); // "Иван Петров"

firstName.set('Сергей');
console.log(fullName()); // "Сергей Петров"
```

#### 3. Effect (Эффект)

```typescript
const counter = signal(0);

// Эффект автоматически выполняется при изменении зависимых сигналов
effect(() => {
  console.log(`Счетчик изменился: ${counter()}`);
});

counter.set(1); // Логирует: "Счетчик изменился: 1"
counter.set(2); // Логирует: "Счетчик изменился: 2"
```

#### 4. Практический пример в компоненте Angular

```typescript
@Component({
  selector: 'app-counter',
  template: `
    <div>
      <p>Счетчик: {{ count() }}</p>
      <p>Удвоенное: {{ doubled() }}</p>
      <button (click)="increment()">+1</button>
    </div>
  `
})
export class CounterComponent {
  count = signal(0);
  doubled = computed(() => this.count() * 2);
  
  increment() {
    this.count.update(v => v + 1);
  }
}
```

### API Signals в Angular

#### Создание и изменение
| Метод | Описание | Пример |
|-------|----------|--------|
| `signal(value)` | Создает сигнал | `signal(0)` |
| `signal.set(value)` | Устанавливает значение | `count.set(5)` |
| `signal.update(fn)` | Обновляет через функцию | `count.update(v => v + 1)` |
| `signal.mutate(fn)` | Мутирует объект/массив | `items.mutate(arr => arr.push(x))` |

#### Вычисляемые значения
| Метод | Описание | Пример |
|-------|----------|--------|
| `computed(fn)` | Вычисляемый сигнал | `computed(() => a() + b())` |
| `effect(fn)` | Побочный эффект | `effect(() => console.log(x()))` |

#### Опции
```typescript
// Сигнал с кастомным сравнением
const user = signal(
  { name: 'John' },
  { equal: (a, b) => a.name === b.name }
);

// Computed с явными зависимостями (для оптимизации)
const total = computed(() => items().reduce((sum, i) => sum + i.price, 0));
```

---

## Сравнительная таблица

| Характеристика | RxJS | Signals |
|----------------|------|---------|
| **Тип данных** | Поток значений во времени | Одиночное реактивное значение |
| **Парадигма** | Push-based (данные "проталкиваются") | Pull-based (данные "запрашиваются") |
| **Синхронность** | Асинхронный | Синхронный |
| **Отписка** | Требуется вручную (утечки памяти!) | Автоматическая (через DI) |
| **Операторы** | 100+ операторов | Минимальный набор (computed, effect) |
| **Кривая обучения** | Крутая | Пологая |
| **Основной use case** | Сложные async потоки, события | Состояние UI компонентов |
| **Glitch-free** | Нет гарантий | Да, гарантировано |
| **Производительность** | Overhead на подписки | Минимальный overhead |
| **Отладка** | Сложнее (стек вызовов) | Проще (синхронный код) |
| **Размер бандла** | ~30KB (tree-shakeable) | Встроено в Angular |

---

## Прямое сравнение на примерах

### Пример 1: Простой счетчик

**RxJS:**
```typescript
import { BehaviorSubject } from 'rxjs';
import { map } from 'rxjs/operators';

const count$ = new BehaviorSubject(0);
const doubled$ = count$.pipe(map(v => v * 2));

// Подписка обязательна для получения значений
const subscription = doubled$.subscribe(v => console.log('Doubled:', v));

// Изменение
count$.next(count$.getValue() + 1);

// ⚠️ Не забыть отписаться при уничтожении!
subscription.unsubscribe();
```

**Signals:**
```typescript
import { signal, computed } from '@angular/core';

const count = signal(0);
const doubled = computed(() => count() * 2);

// Просто читаем значение - подписка не нужна
console.log('Doubled:', doubled());

// Изменение
count.update(v => v + 1);

// ✅ Отписка не нужна
```

### Пример 2: Форма с валидацией

**RxJS:**
```typescript
import { combineLatest, BehaviorSubject } from 'rxjs';
import { map } from 'rxjs/operators';

const email$ = new BehaviorSubject('');
const password$ = new BehaviorSubject('');

const isValid$ = combineLatest([email$, password$]).pipe(
  map(([email, password]) => 
    email.includes('@') && password.length >= 8
  )
);

// Нужна подписка
isValid$.subscribe(valid => {
  submitButton.disabled = !valid;
});

// Обновление
email$.next('user@example.com');
password$.next('password123');
```

**Signals:**
```typescript
const email = signal('');
const password = signal('');

const isValid = computed(() => 
  email().includes('@') && password().length >= 8
);

// В шаблоне Angular - без подписки
// <button [disabled]="!isValid()">Submit</button>

// Обновление
email.set('user@example.com');
password.set('password123');
```

### Пример 3: Список с фильтрацией

**RxJS:**
```typescript
import { BehaviorSubject, combineLatest } from 'rxjs';
import { map } from 'rxjs/operators';

const items$ = new BehaviorSubject<Item[]>([]);
const searchTerm$ = new BehaviorSubject('');
const sortOrder$ = new BehaviorSubject<'asc' | 'desc'>('asc');

const filteredItems$ = combineLatest([items$, searchTerm$, sortOrder$]).pipe(
  map(([items, search, order]) => {
    let result = items.filter(i => i.name.includes(search));
    return order === 'asc' 
      ? result.sort((a, b) => a.name.localeCompare(b.name))
      : result.sort((a, b) => b.name.localeCompare(a.name));
  })
);

filteredItems$.subscribe(items => renderList(items));
```

**Signals:**
```typescript
const items = signal<Item[]>([]);
const searchTerm = signal('');
const sortOrder = signal<'asc' | 'desc'>('asc');

const filteredItems = computed(() => {
  let result = items().filter(i => i.name.includes(searchTerm()));
  return sortOrder() === 'asc'
    ? result.sort((a, b) => a.name.localeCompare(b.name))
    : result.sort((a, b) => b.name.localeCompare(a.name));
});

// В шаблоне: {{ filteredItems() }}
```

### Пример 4: HTTP запросы (где RxJS превосходит)

**RxJS (отлично подходит):**
```typescript
import { fromEvent } from 'rxjs';
import { switchMap, catchError, retry, debounceTime } from 'rxjs/operators';

// Отмена предыдущего запроса при новом клике
fromEvent(button, 'click').pipe(
  debounceTime(300),              // Защита от двойного клика
  switchMap(() => 
    this.http.get('/api/data').pipe(
      retry(3),                    // Повтор при ошибке
      catchError(err => of({ error: true }))
    )
  )
).subscribe(data => this.render(data));

// Параллельные запросы
forkJoin([
  this.http.get('/api/users'),
  this.http.get('/api/posts'),
  this.http.get('/api/comments')
]).subscribe(([users, posts, comments]) => {
  // Все три запроса завершились
});

// Отмена запроса при уничтожении компонента
this.http.get('/api/data').pipe(
  takeUntil(this.destroy$)
).subscribe();
```

**Signals (менее удобно для HTTP):**
```typescript
const loading = signal(false);
const data = signal<Data | null>(null);
const error = signal<Error | null>(null);

async function fetchData() {
  loading.set(true);
  error.set(null);
  
  try {
    const result = await fetch('/api/data');
    data.set(await result.json());
  } catch (e) {
    error.set(e as Error);
  } finally {
    loading.set(false);
  }
}

// Нет встроенной отмены, retry, debounce
```

### Пример 5: WebSocket/Real-time данные (где RxJS превосходит)

**RxJS:**
```typescript
import { webSocket } from 'rxjs/webSocket';
import { retryWhen, delay, tap } from 'rxjs/operators';

const socket$ = webSocket('ws://localhost:8080');

socket$.pipe(
  retryWhen(errors => errors.pipe(
    tap(err => console.log('Reconnecting...')),
    delay(3000)
  ))
).subscribe({
  next: msg => handleMessage(msg),
  error: err => console.error(err)
});

// Отправка сообщений
socket$.next({ type: 'subscribe', channel: 'updates' });
```

---

## Когда использовать что?

### Используйте **RxJS** когда:

| Сценарий | Почему RxJS |
|----------|-------------|
| 🔄 Сложные асинхронные потоки | Богатый набор операторов |
| ⏱️ Debounce, throttle, retry | Встроенные операторы |
| 🔀 Комбинирование источников | combineLatest, merge, forkJoin |
| 📡 WebSocket, SSE | webSocket, fromEventSource |
| ❌ Отмена запросов | switchMap, takeUntil |
| 🔁 Polling с интервалом | interval, timer |
| 📊 Обработка событий DOM | fromEvent с операторами |

### Используйте **Signals** когда:

| Сценарий | Почему Signals |
|----------|----------------|
| 📊 Состояние UI компонента | Простота, читаемость |
| 🧮 Вычисляемые значения | computed автоматически |
| ⚡ Производительность | Меньше overhead |
| 🎯 Синхронные обновления | Glitch-free гарантии |
| 🆕 Новый Angular проект | Современный подход |
| 👶 Простые случаи | Низкий порог входа |

### Комбинируйте оба подхода:

```typescript
@Component({...})
export class UserComponent {
  // Signals для UI состояния
  selectedUserId = signal<number | null>(null);
  isLoading = signal(false);
  
  // RxJS для HTTP с конвертацией в Signal
  users = toSignal(
    this.http.get<User[]>('/api/users').pipe(
      retry(2),
      catchError(() => of([]))
    ),
    { initialValue: [] }
  );
  
  // Computed на основе сигналов
  selectedUser = computed(() => 
    this.users().find(u => u.id === this.selectedUserId())
  );
}
```

---

## Интеграция RxJS и Signals в Angular

Angular предоставляет утилиты для конвертации между RxJS и Signals:

### Observable → Signal

```typescript
import { toSignal } from '@angular/core/rxjs-interop';

// Базовое преобразование
const data$ = this.http.get<Data>('/api/data');
const dataSignal = toSignal(data$);
// dataSignal() может быть undefined до получения данных

// С начальным значением
const dataSignal = toSignal(data$, { initialValue: null });
// dataSignal() никогда не undefined

// С обработкой ошибок
const dataSignal = toSignal(data$, { 
  initialValue: null,
  rejectErrors: true  // выбросит ошибку при чтении
});
```

### Signal → Observable

```typescript
import { toObservable } from '@angular/core/rxjs-interop';

const count = signal(0);
const count$ = toObservable(count);

// Теперь можно использовать RxJS операторы
count$.pipe(
  debounceTime(300),
  distinctUntilChanged()
).subscribe(value => console.log(value));
```

### Практический пример интеграции

```typescript
@Component({
  selector: 'app-search',
  template: `
    <input [ngModel]="searchTerm()" (ngModelChange)="searchTerm.set($event)">
    
    @if (loading()) {
      <div>Загрузка...</div>
    }
    
    @for (result of results(); track result.id) {
      <div>{{ result.name }}</div>
    }
  `
})
export class SearchComponent {
  searchTerm = signal('');
  loading = signal(false);
  
  // Конвертируем signal в observable для debounce
  private searchTerm$ = toObservable(this.searchTerm);
  
  // Результаты поиска с RxJS логикой, но как Signal
  results = toSignal(
    this.searchTerm$.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      filter(term => term.length > 2),
      tap(() => this.loading.set(true)),
      switchMap(term => 
        this.http.get<Result[]>(`/api/search?q=${term}`).pipe(
          catchError(() => of([]))
        )
      ),
      tap(() => this.loading.set(false))
    ),
    { initialValue: [] }
  );
}
```

---

## Паттерны и лучшие практики

### RxJS: Отписка от подписок

```typescript
// ❌ Плохо - утечка памяти
export class BadComponent {
  ngOnInit() {
    this.data$.subscribe(data => this.data = data);
  }
}

// ✅ Хорошо - takeUntil
export class GoodComponent implements OnDestroy {
  private destroy$ = new Subject<void>();
  
  ngOnInit() {
    this.data$.pipe(
      takeUntil(this.destroy$)
    ).subscribe(data => this.data = data);
  }
  
  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }
}

// ✅ Лучше - async pipe в шаблоне
@Component({
  template: `{{ data$ | async }}`
})
export class BetterComponent {
  data$ = this.service.getData();
}

// ✅ Лучше всего - Signals
@Component({
  template: `{{ data() }}`
})
export class BestComponent {
  data = toSignal(this.service.getData());
}
```

### Signals: Избегайте эффектов для производных значений

```typescript
// ❌ Плохо - эффект для вычисления
const firstName = signal('John');
const lastName = signal('Doe');
const fullName = signal('');

effect(() => {
  fullName.set(`${firstName()} ${lastName()}`);
});

// ✅ Хорошо - computed
const fullName = computed(() => `${firstName()} ${lastName()}`);
```

---

## Резюме

| Аспект | RxJS | Signals |
|--------|------|---------|
| **Сложность** | Высокая | Низкая |
| **Мощность** | Очень высокая | Средняя |
| **Async операции** | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| **UI состояние** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Производительность** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Отладка** | ⭐⭐ | ⭐⭐⭐⭐ |
| **Будущее Angular** | Поддержка | Основной подход |

**Вывод:** В современном Angular используйте **Signals для состояния компонентов** и **RxJS для сложных асинхронных операций**. Они отлично дополняют друг друга!
