# Angular Guidelines - Finance Dashboard Project

> **Versión**: Angular 20+  
> **Última actualización**: Febrero 2025  
> **Basado en**: Angular official docs + Gentleman Programming best practices

---

## 📐 1. ARQUITECTURA (The Scope Rule)

### Regla de Oro: "Scope determines structure"

| Uso | Ubicación |
|-----|-----------|
| Usado por 1 feature | `features/[feature]/components/` |
| Usado por 2+ features | `features/shared/components/` |

### Estructura del Proyecto

```
src/app/
├── core/                       # App-wide singletons
│   ├── services/              # Storage, export, theme
│   ├── interceptors/          # HTTP interceptors
│   ├── guards/                # Route guards
│   └── models/                # Shared interfaces
│
├── features/
│   ├── [feature-name]/
│   │   ├── [feature-name].ts  # Main component (same name as folder)
│   │   ├── components/        # Feature-specific components
│   │   ├── services/          # Feature-specific services
│   │   └── models/            # Feature-specific types
│   │
│   └── shared/                # ONLY for 2+ feature usage
│       ├── components/
│       ├── services/
│       └── pipes/
│
├── layout/                    # App layout components
│   ├── layout.ts
│   └── components/
│
├── app.ts                     # Root component
├── app.config.ts              # Providers
├── routes.ts                  # Routing config
└── main.ts                    # Bootstrap
```

### Nomenclatura de Archivos (SIN SUFIJOS)

```
✅ user-profile.ts
❌ user-profile.component.ts

✅ transactions.ts
❌ transactions.service.ts

✅ transaction.ts
❌ transaction.model.ts
```

**La carpeta define el tipo. No redundar en el nombre.**

---

## 🎯 2. CORE PATTERNS (Angular 20+)

### Standalone Components (REQUERIDO)

**Por defecto en Angular 20. NO especificar `standalone: true`.**

```typescript
import { Component, ChangeDetectionStrategy } from '@angular/core';

@Component({
  selector: 'app-user',
  imports: [CommonModule],
  changeDetection: ChangeDetectionStrategy.OnPush, // SIEMPRE
  template: `...`
})
export class UserComponent {}
```

### Input/Output Functions (REQUERIDO)

```typescript
// ✅ SIEMPRE: Function-based
readonly user = input.required<User>();
readonly disabled = input(false);
readonly selected = output<User>();
readonly checked = model(false);  // Two-way binding

// ❌ NUNCA: Decorators
@Input() user: User;
@Output() selected = new EventEmitter<User>();
```

### Signals para Estado (REQUERIDO)

```typescript
// State
readonly count = signal(0);
readonly doubled = computed(() => this.count() * 2);

// Update
this.count.set(5);
this.count.update(prev => prev + 1);

// Side effects
effect(() => {
  localStorage.setItem('count', this.count().toString())
});
```

### NO Lifecycle Hooks (REQUERIDO)

**Los signals reemplazan los lifecycle hooks.**

```typescript
// ❌ NUNCA: Lifecycle hooks
ngOnInit() {
  this.loadUser();
}

ngOnChanges(changes: SimpleChanges) {
  if (changes['userId']) {
    this.loadUser();
  }
}

// ✅ SIEMPRE: Signals + effect
readonly userId = input.required<string>();
readonly user = signal<User | null>(null);

private userEffect = effect(() => {
  this.loadUser(this.userId());
});

// ✅ Para datos derivados, usar computed
readonly displayName = computed(() => 
  this.user()?.name ?? 'Guest'
);
```

#### Cuándo usar qué

| Necesidad | Usar |
|-----------|------|
| Reaccionar a cambios de input | `effect()` observando el input signal |
| Estado derivado/computado | `computed()` |
| Side effects (API, localStorage) | `effect()` |
| Cleanup al destruir | `DestroyRef` + `inject()` |

```typescript
// Cleanup
private readonly destroyRef = inject(DestroyRef);

constructor() {
  const sub = someObservable$.subscribe();
  this.destroyRef.onDestroy(() => sub.unsubscribe());
}
```

### inject() sobre Constructor (REQUERIDO)

```typescript
// ✅ SIEMPRE
private readonly http = inject(HttpClient);

// ❌ NUNCA
constructor(private http: HttpClient) {}
```

### Control Flow Nativo (REQUERIDO)

```html
@if (loading()) {
  <spinner />
} @else {
  @for (item of items(); track item.id) {
    <item-card [data]="item" />
  } @empty {
    <p>No items</p>
  }
}

@switch (status()) {
  @case ('active') { <span>Active</span> }
  @default { <span>Unknown</span> }
}
```

### RxJS - Solo cuando sea necesario

**Signals son el default. Usar RxJS SOLO para operaciones async complejas.**

| Usar Signals | Usar RxJS |
|--------------|-----------|
| Estado de componente | Combinar múltiples streams |
| Valores derivados | Debounce/throttle |
| API call simple | Race conditions |
| Input/Output | WebSockets, real-time |
| | Retry logic complejo |

```typescript
// ✅ API call simple - usar signals
readonly user = signal<User | null>(null);
readonly loading = signal(false);

async loadUser(id: string) {
  this.loading.set(true);
  this.user.set(
    await firstValueFrom(this.http.get<User>(`/api/users/${id}`))
  );
  this.loading.set(false);
}

// ✅ Stream complejo - usar RxJS
readonly searchResults$ = this.searchTerm$.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(term => this.http.get<Results>(`/api/search?q=${term}`))
);

// Convertir a signal cuando se necesite en template
readonly searchResults = toSignal(this.searchResults$, { 
  initialValue: [] 
});
```

### Zoneless Angular (REQUERIDO)

**Angular 20 es zoneless por defecto.**

```typescript
// main.ts
bootstrapApplication(AppComponent, {
  providers: [
    provideZonelessChangeDetection() // ✅ ESTABLE en v20
  ]
});
```

**Eliminar ZoneJS:**
```bash
npm uninstall zone.js
```

**Eliminar de `angular.json` polyfills:**
```json
// ELIMINAR estas líneas:
"polyfills": ["zone.js", "zone.js/testing"]
```

#### Requisitos Zoneless

- Usar `OnPush` change detection
- Usar signals para estado (notifica automáticamente)
- Usar `AsyncPipe` para observables
- Usar `markForCheck()` cuando sea necesario

---

## 📝 3. FORMULARIOS

### Cuándo usar qué

| Caso de uso | Recomendación |
|-------------|---------------|
| Apps nuevas con signals | Signal Forms (experimental) |
| Apps de producción | Reactive Forms |
| Formularios simples | Template-driven |

### Reactive Forms (PRODUCCIÓN)

```typescript
import { FormBuilder, Validators, ReactiveFormsModule } from '@angular/forms';

@Component({
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <input formControlName="email" type="email" />
      <input formControlName="password" type="password" />
      <button type="submit" [disabled]="form.invalid">Login</button>
    </form>
  `
})
export class LoginComponent {
  private readonly fb = inject(FormBuilder);

  form = this.fb.nonNullable.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });
  
  submit() {
    if (this.form.valid) {
      const { email, password } = this.form.getRawValue();
      // ...
    }
  }
}
```

#### Puntos clave

- SIEMPRE usar `fb.nonNullable.group()` para type safety
- Usar `getRawValue()` para obtener valores tipados
- Reactive Forms son síncronos (más fáciles de testear)

### Formularios anidados y FormArray

```typescript
form = this.fb.nonNullable.group({
  name: [''],
  address: this.fb.group({
    street: [''],
    city: [''],
  }),
  phones: this.fb.array([this.fb.control('')]),
});

get phones() {
  return this.form.get('phones') as FormArray;
}

addPhone() {
  this.phones.push(this.fb.control(''));
}
```

---

## ⚡ 4. PERFORMANCE

### NgOptimizedImage (REQUERIDO para imágenes)

```typescript
import { NgOptimizedImage } from '@angular/common';

@Component({
  imports: [NgOptimizedImage],
  template: `
    <!-- LCP image: agregar priority -->
    <img ngSrc="hero.jpg" width="800" height="400" priority>
    
    <!-- Regular: lazy loaded por defecto -->
    <img ngSrc="thumb.jpg" width="200" height="200">
    
    <!-- Fill mode (parent necesita position: relative) -->
    <img ngSrc="bg.jpg" fill>
    
    <!-- Con placeholder -->
    <img ngSrc="photo.jpg" width="400" height="300" placeholder>
  `
})
```

#### Reglas

- SIEMPRE especificar `width` y `height` (o `fill`)
- Agregar `priority` a imagen LCP (Largest Contentful Paint)
- Usar `ngSrc` no `src`
- Parent de imagen `fill` debe tener `position: relative/fixed/absolute`

### @defer - Lazy Components

```html
@defer (on viewport) {
  <heavy-component />
} @placeholder {
  <p>Placeholder shown immediately</p>
} @loading (minimum 200ms) {
  <spinner />
} @error {
  <p>Failed to load</p>
}
```

#### Triggers

| Trigger | Cuándo usar |
|---------|-------------|
| `on viewport` | Contenido below the fold |
| `on interaction` | Cargar al click/focus/hover |
| `on idle` | Cargar cuando browser está idle |
| `on timer(500ms)` | Cargar después de delay |
| `when condition` | Cargar cuando expresión es true |

```html
<!-- Múltiples triggers -->
@defer (on viewport; on interaction) {
  <comments />
}

<!-- Condicional -->
@defer (when showComments()) {
  <comments />
}
```

### Lazy Routes

```typescript
// Single component
{
  path: 'admin',
  loadComponent: () => import('./features/admin/admin')
    .then(c => c.AdminComponent)
}

// Feature con child routes
{
  path: 'users',
  loadChildren: () => import('./features/users/routes')
    .then(m => m.USERS_ROUTES)
}
```

### Computaciones lentas

| Solución | Cuándo |
|----------|--------|
| Optimizar algoritmo | Primera opción siempre |
| Pure pipes | Cachear resultado único |
| Memoización | Cachear múltiples resultados |
| `computed()` | Estado derivado de signals |

**NUNCA** disparar reflows/repaints en lifecycle hooks.

---

## 🎨 5. ESTILO DE CÓDIGO

### Orden de miembros del componente

```typescript
@Component({...})
export class UserProfileComponent {
  // 1. Dependencias inyectadas
  private readonly userService = inject(UserService);
  
  // 2. Inputs/Outputs
  readonly userId = input.required<string>();
  readonly userSaved = output<User>();
  
  // 3. Estado interno
  private readonly _loading = signal(false);
  readonly loading = this._loading.asReadonly();
  
  // 4. Computed
  protected readonly displayName = computed(() => 
    this.user()?.name ?? 'Guest'
  );
  
  // 5. Effects
  private userEffect = effect(() => {
    // ...
  });
  
  // 6. Métodos
  save(): void { 
    // ...
  }
}
```

### Otras reglas

- `inject()` sobre constructor injection
- `class` y `style` bindings sobre `ngClass`/`ngStyle`
- `protected` para miembros solo usados en template
- `readonly` para inputs, outputs, queries
- Nombrar handlers por acción (`saveUser`) no por evento (`handleClick`)
- Mantener lifecycle hooks simples - delegar a métodos bien nombrados
- Un concepto por archivo

---

## 🧪 6. TESTING

### Unit tests de servicios

```typescript
describe('TransactionsService', () => {
  let service: TransactionsService;
  
  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(TransactionsService);
  });
  
  it('should create transaction', () => {
    const data: TransactionCreate = {
      type: 'expense',
      amount: 100,
      categoryId: '1',
      description: 'Test',
      date: new Date()
    };
    
    const result = service.create(data);
    
    expect(result.id).toBeDefined();
    expect(result.amount).toBe(100);
  });
});
```

### Component tests

```typescript
describe('TransactionsComponent', () => {
  it('should filter transactions by type', () => {
    const fixture = TestBed.createComponent(TransactionsComponent);
    const component = fixture.componentInstance;
    
    component.filterType.set('income');
    
    const filtered = component.filteredTransactions();
    expect(filtered.every(tx => tx.type === 'income')).toBe(true);
  });
});
```

---

## 📚 7. RECURSOS

- [Angular Signals](https://angular.dev/guide/signals)
- [Control Flow](https://angular.dev/guide/templates/control-flow)
- [Zoneless](https://angular.dev/guide/zoneless)
- [Image Optimization](https://angular.dev/guide/image-optimization)
- [Defer](https://angular.dev/guide/defer)
- [Performance](https://angular.dev/best-practices/runtime-performance)
- [Style Guide](https://angular.dev/style-guide)

---

## ⚠️ ANTI-PATTERNS A EVITAR

```typescript
// ❌ Lifecycle hooks
ngOnInit() { }
ngOnChanges() { }
ngOnDestroy() { }

// ❌ Decorators para input/output
@Input() value: string;
@Output() change = new EventEmitter();

// ❌ Constructor injection
constructor(private http: HttpClient) {}

// ❌ Sufijos redundantes
user-profile.component.ts
transactions.service.ts

// ❌ ngClass/ngStyle
[ngClass]="{'active': isActive}"
[ngStyle]="{'color': color}"

// ❌ RxJS para estado simple
private userSubject = new BehaviorSubject<User>(null);
user$ = this.userSubject.asObservable();

// ❌ Zone.js en Angular 20+
import 'zone.js';
```

---

**Última actualización**: Febrero 2025 - Angular 20.x  
**Mantener este documento actualizado con cada cambio importante del proyecto.**
