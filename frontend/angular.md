# 🅰️ Angular Interview Questions — Complete Guide

> **Training checkpoint · Build:** Implement one routed feature and show its loading, empty, success, and error states. [Training path](../training/TRAINING-ARCHITECTURE.md#how-the-training-fits-together).

> **100+ questions** grouped by concept · With definitions, ✅ good examples, ❌ bad examples & 📚 reference links.
> Use `Ctrl+F` / `Cmd+F` to jump to any topic.

---

## 📋 Table of Contents
1. [Components & Templates](#1-components--templates)
2. [Directives](#2-directives)
3. [Dependency Injection & Services](#3-dependency-injection--services)
4. [Angular Modules & Standalone Components](#4-angular-modules--standalone-components)
5. [Routing & Navigation](#5-routing--navigation)
6. [Forms — Template-Driven & Reactive](#6-forms--template-driven--reactive)
7. [Change Detection & Performance](#7-change-detection--performance)
8. [Pipes](#8-pipes)
9. [HTTP & Interceptors](#9-http--interceptors)
10. [Angular Compilation, Build & Optimization](#10-angular-compilation-build--optimization)
11. [Frontend Design Patterns](#frontend-design-patterns)

---

# 1. Components & Templates

> 📚 Reference: https://angular.dev/guide/components
> 📚 Medium: https://medium.com/angular-in-depth/the-essential-difference-between-constructor-and-ngoninit-in-angular-c9930c209a42

---

## 1.1 Component Basics & the @Component Decorator

### Q1. What is an Angular Component? How do you create one, what are its parts, and what is the role of the @Component decorator?

**Answer:**
A component is the fundamental building block of Angular UI — it controls a patch of screen called a view. Every component consists of a TypeScript class holding logic and data, an HTML template defining the view, optional CSS styles scoped to the component, and a `@Component` decorator binding them together. The decorator tells Angular this class is a component and provides metadata like `selector`, `templateUrl`, and `changeDetection` strategy.

❌ **Wrong — missing decorator, Angular won't recognize this as a component:**
```typescript
class ProductCard {
  title = 'Widget';
}
```

✅ **Correct:**
```typescript
import { Component, Input, ChangeDetectionStrategy } from '@angular/core';

@Component({
  selector: 'app-product-card',
  templateUrl: './product-card.component.html',
  styleUrls: ['./product-card.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class ProductCardComponent {
  @Input() title: string = '';
  @Input() price: number = 0;
}
```

---

### Q2. What are Angular lifecycle hooks? Explain ngOnInit, ngOnDestroy, ngOnChanges, ngAfterViewInit, and ngAfterContentInit with their correct use cases.

**Answer:**
Lifecycle hooks are methods Angular calls at specific moments in a component's life. `ngOnInit` runs once after the first `ngOnChanges` and is ideal for initialization logic. `ngOnDestroy` runs before Angular destroys the component — use it to clean up subscriptions. `ngOnChanges` fires whenever an `@Input` property changes. `ngAfterViewInit` fires after the component's view and child views are initialized. `ngAfterContentInit` fires after content projected via `ng-content` is initialized.

❌ **Wrong — doing HTTP calls in constructor, not cleaning up subscriptions:**
```typescript
export class UserComponent {
  constructor(private userService: UserService) {
    // Bad: constructor should only inject dependencies
    this.userService.getUsers().subscribe(u => this.users = u);
  }
  // No ngOnDestroy — memory leak!
}
```

✅ **Correct:**
```typescript
import { Component, OnInit, OnDestroy, OnChanges, SimpleChanges, Input } from '@angular/core';
import { Subject } from 'rxjs';
import { takeUntil } from 'rxjs/operators';

@Component({ selector: 'app-user', template: '' })
export class UserComponent implements OnInit, OnDestroy, OnChanges {
  @Input() userId!: string;
  private destroy$ = new Subject<void>();

  constructor(private userService: UserService) {}

  ngOnChanges(changes: SimpleChanges): void {
    if (changes['userId'] && !changes['userId'].firstChange) {
      this.loadUser();
    }
  }

  ngOnInit(): void {
    this.loadUser();
  }

  private loadUser(): void {
    this.userService.getUser(this.userId)
      .pipe(takeUntil(this.destroy$))
      .subscribe(user => this.user = user);
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

```mermaid
sequenceDiagram
    participant A as Angular
    participant C as Component

    A->>C: constructor()
    Note over C: Dependency injection only
    A->>C: ngOnChanges(changes)
    Note over C: @Input values set (runs before ngOnInit and on every input change)
    A->>C: ngOnInit()
    Note over C: Initialization logic, HTTP calls
    A->>C: ngDoCheck()
    Note over C: Custom change detection
    A->>C: ngAfterContentInit()
    Note over C: ng-content projected (once)
    A->>C: ngAfterContentChecked()
    Note over C: After every content check
    A->>C: ngAfterViewInit()
    Note over C: ViewChild/ViewChildren available (once)
    A->>C: ngAfterViewChecked()
    Note over C: After every view check
    A->>C: ngOnDestroy()
    Note over C: Cleanup subscriptions, timers
```

---

### Q3. How do @Input and @Output work? What are the rules for passing data between parent and child components?

**Answer:**
`@Input()` allows a parent component to pass data down to a child. `@Output()` with an `EventEmitter` allows a child to emit events up to the parent. This is the standard unidirectional data flow in Angular. Input properties can have aliases, default values, and transform functions (Angular 16+). Output events should use `EventEmitter` typed with the emitted value.

❌ **Wrong — mutating the input directly and not emitting output:**
```typescript
// Child
@Input() items: string[] = [];

addItem() {
  this.items.push('new'); // Bad: mutating parent's reference
}
```

✅ **Correct:**
```typescript
// child.component.ts
import { Component, Input, Output, EventEmitter } from '@angular/core';

@Component({
  selector: 'app-item-list',
  template: `
    <ul><li *ngFor="let item of items">{{ item }}</li></ul>
    <button (click)="onAdd()">Add</button>
  `
})
export class ItemListComponent {
  @Input() items: string[] = [];
  @Output() itemAdded = new EventEmitter<string>();

  onAdd(): void {
    this.itemAdded.emit('new item');
  }
}

// parent.component.html
// <app-item-list [items]="myItems" (itemAdded)="handleAdd($event)"></app-item-list>
```

---

### Q4. What are ViewChild and ContentChild? How do they differ, and when do you use each?

**Answer:**
`@ViewChild` queries an element or directive in the component's own template. `@ContentChild` queries an element or directive projected into the component via `<ng-content>`. `ViewChild` is available after `ngAfterViewInit`, and `ContentChild` after `ngAfterContentInit`. Accessing them before their respective lifecycle hooks returns `undefined`.

❌ **Wrong — accessing ViewChild in ngOnInit (too early):**
```typescript
@ViewChild('myInput') inputRef!: ElementRef;

ngOnInit() {
  this.inputRef.nativeElement.focus(); // undefined here!
}
```

✅ **Correct:**
```typescript
import { Component, ViewChild, ContentChild, ElementRef, AfterViewInit, AfterContentInit } from '@angular/core';

@Component({
  selector: 'app-panel',
  template: `<input #myInput type="text"><ng-content></ng-content>`
})
export class PanelComponent implements AfterViewInit, AfterContentInit {
  @ViewChild('myInput') inputRef!: ElementRef;
  @ContentChild('projectedBtn') btnRef!: ElementRef;

  ngAfterViewInit(): void {
    this.inputRef.nativeElement.focus(); // Safe here
  }

  ngAfterContentInit(): void {
    console.log('Projected button:', this.btnRef);
  }
}
```

---

### Q5. Explain ng-content and content projection. What are multi-slot projection and conditional projection?

**Answer:**
Content projection allows a parent to insert HTML into designated slots of a child component using `<ng-content>`. Multi-slot projection uses the `select` attribute to route different content to different slots based on CSS selectors. Conditional projection with `ngTemplateOutlet` lets you render projected content conditionally. This is Angular's equivalent of "slots" in Web Components.

❌ **Wrong — trying to project content without ng-content:**
```typescript
@Component({
  selector: 'app-card',
  template: `<div class="card"><!-- content never appears --></div>`
})
export class CardComponent {}
// <app-card><p>This text is lost</p></app-card>
```

✅ **Correct — multi-slot projection:**
```typescript
@Component({
  selector: 'app-card',
  template: `
    <div class="card">
      <div class="card-header">
        <ng-content select="[card-title]"></ng-content>
      </div>
      <div class="card-body">
        <ng-content select="[card-body]"></ng-content>
      </div>
      <div class="card-footer">
        <ng-content></ng-content>
      </div>
    </div>
  `
})
export class CardComponent {}

// Usage:
// <app-card>
//   <h2 card-title>My Title</h2>
//   <p card-body>Body content</p>
//   <button>Footer button</button>
// </app-card>
```

---

### Q6. What are @HostBinding and @HostListener? How do you apply them in a component vs a directive?

**Answer:**
`@HostBinding` binds a property of the host element to a component/directive property. `@HostListener` listens to events on the host element. They allow a component or directive to interact with its host DOM element without using `ElementRef` directly, keeping the code clean and testable. Both can also be expressed in the `host` metadata object of `@Component` or `@Directive`.

❌ **Wrong — manually manipulating DOM with ElementRef:**
```typescript
constructor(private el: ElementRef) {}
ngOnInit() {
  this.el.nativeElement.style.backgroundColor = 'yellow'; // Brittle, not SSR-safe
  this.el.nativeElement.addEventListener('click', () => { ... });
}
```

✅ **Correct:**
```typescript
import { Component, HostBinding, HostListener } from '@angular/core';

@Component({
  selector: 'app-highlight-box',
  template: `<ng-content></ng-content>`
})
export class HighlightBoxComponent {
  @HostBinding('style.background-color') bgColor = 'white';
  @HostBinding('class.active') isActive = false;

  @HostListener('mouseenter')
  onMouseEnter(): void {
    this.bgColor = 'yellow';
    this.isActive = true;
  }

  @HostListener('mouseleave')
  onMouseLeave(): void {
    this.bgColor = 'white';
    this.isActive = false;
  }
}
```

---

### Q7. How do you create and use dynamic components in Angular?

**Answer:**
Dynamic components are created at runtime rather than declared in a template. Use `ViewContainerRef.createComponent()` (Angular 13+) passing the component class directly. Before Angular 13, `ComponentFactoryResolver` was required. Dynamic components are useful for modals, toasts, and plugin-style architectures.

❌ **Wrong — old API still used in Angular 13+:**
```typescript
// Deprecated approach
const factory = this.resolver.resolveComponentFactory(AlertComponent);
this.container.createComponent(factory);
```

✅ **Correct (Angular 13+):**
```typescript
import { Component, ViewChild, ViewContainerRef } from '@angular/core';
import { AlertComponent } from './alert.component';

@Component({
  selector: 'app-root',
  template: `<ng-container #container></ng-container>`
})
export class AppComponent {
  @ViewChild('container', { read: ViewContainerRef }) container!: ViewContainerRef;

  showAlert(message: string): void {
    this.container.clear();
    const ref = this.container.createComponent(AlertComponent);
    ref.instance.message = message;
    ref.instance.closed.subscribe(() => ref.destroy());
  }
}
```

---

### Q8. What are the different component communication patterns in Angular?

**Answer:**
Angular supports several patterns: (1) `@Input/@Output` for parent-child communication, (2) a shared `Service` with `BehaviorSubject` for sibling or distant component communication, (3) `@ViewChild` for direct parent-to-child method calls, (4) `EventBus` pattern using a service, and (5) NgRx/signals store for application-wide state. Choosing the right pattern depends on the relationship between components and the complexity of the data flow.

❌ **Wrong — using global variables or direct DOM manipulation for cross-component communication:**
```typescript
// Anti-pattern: global state
(window as any).sharedData = { user: 'John' };
// Another component reads it — untestable, no change detection
```

✅ **Correct — shared service with BehaviorSubject:**
```typescript
// shared.service.ts
import { Injectable } from '@angular/core';
import { BehaviorSubject } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class SharedService {
  private userSubject = new BehaviorSubject<string>('');
  user$ = this.userSubject.asObservable();

  setUser(name: string): void {
    this.userSubject.next(name);
  }
}

// Component A (sender)
this.sharedService.setUser('John');

// Component B (receiver)
this.sharedService.user$.pipe(takeUntil(this.destroy$)).subscribe(name => this.userName = name);
```

```mermaid
flowchart LR
    A["🖱️ User Interaction\n(button click, form submit)"] --> B["📢 Action dispatched\nstore.dispatch(loadUsers())"]
    B --> C["⚙️ Reducer\npure function: (state, action) => newState"]
    C --> D["🗄️ Store\nimmutable state tree"]
    D --> E["📡 Selector\nselect(selectUsers)"]
    E --> F["🧩 Component\nasync pipe / subscribe"]
    F --> A

    B --> G["🔄 Effect (side effects)\nAPI calls, routing"]
    G --> B

    style A fill:#4caf50,color:#fff
    style B fill:#ff9800,color:#fff
    style C fill:#9c27b0,color:#fff
    style D fill:#1565c0,color:#fff
    style E fill:#00838f,color:#fff
    style F fill:#2196f3,color:#fff
    style G fill:#e53935,color:#fff
```

---

### Q9. What is the difference between a component's constructor and ngOnInit? When should you use each?

**Answer:**
The constructor is a TypeScript/JavaScript concept called before Angular sets up the component — it should only be used for dependency injection. `ngOnInit` is an Angular lifecycle hook called after Angular initializes all data-bound properties — it's the right place for initialization logic, HTTP calls, and setting up subscriptions. Using the constructor for business logic makes testing harder because Angular DI isn't fully set up yet.

❌ **Wrong:**
```typescript
export class DashboardComponent {
  data: any;
  constructor(private api: ApiService) {
    // Bad: @Input values not available yet
    this.api.getData().subscribe(d => this.data = d);
  }
}
```

✅ **Correct:**
```typescript
export class DashboardComponent implements OnInit {
  @Input() userId!: string;
  data: any;

  constructor(private api: ApiService) {}
  // Constructor only injects — no logic

  ngOnInit(): void {
    // @Input values are available here
    this.api.getData(this.userId).subscribe(d => this.data = d);
  }
}
```

---

### Q10. What is ng-template, ng-container, and how do they differ from regular HTML elements?

**Answer:**
`ng-template` defines a template fragment that is not rendered by default — it must be explicitly instantiated with `ngTemplateOutlet` or structural directives. `ng-container` is a grouping element that renders its children without adding any DOM element itself. Regular HTML elements always appear in the DOM. Use `ng-container` to apply structural directives without adding wrapper divs, and `ng-template` for reusable template fragments.

❌ **Wrong — using a div just to apply *ngIf causing layout issues:**
```html
<div *ngIf="isLoggedIn">
  <span>Welcome</span>
  <span>User</span>
</div>
<!-- The div breaks flexbox layout -->
```

✅ **Correct:**
```html
<!-- ng-container: no extra DOM element -->
<ng-container *ngIf="isLoggedIn">
  <span>Welcome</span>
  <span>User</span>
</ng-container>

<!-- ng-template: reusable fragment -->
<ng-template #loadingTpl>
  <app-spinner></app-spinner>
</ng-template>

<div *ngIf="data; else loadingTpl">
  {{ data | json }}
</div>

<!-- ngTemplateOutlet: explicit render -->
<ng-container *ngTemplateOutlet="loadingTpl"></ng-container>
```

---

# 2. Directives

> 📚 Reference: https://angular.dev/guide/directives
> 📚 Medium: https://medium.com/angular-in-depth/exploring-angular-dom-abstractions-80b3ebcfc02

---

## 2.1 Structural & Attribute Directives

### Q11. What are structural directives? Explain *ngIf, *ngFor, and *ngSwitch with their de-sugared forms.

**Answer:**
Structural directives change the DOM layout by adding or removing elements. They use the `*` prefix as syntactic sugar that Angular de-sugars into `<ng-template>` syntax. `*ngIf` conditionally renders an element. `*ngFor` repeats an element for each item in a collection. `*ngSwitch` renders one of several possible elements based on a matching value.

❌ **Wrong — using hidden instead of ngIf (element remains in DOM):**
```html
<app-heavy-component [hidden]="!isVisible"></app-heavy-component>
<!-- Component is created and running even when hidden -->
```

✅ **Correct — de-sugared forms shown:**
```html
<!-- *ngIf sugar -->
<div *ngIf="isLoggedIn; else guestTpl">Welcome back!</div>
<!-- De-sugared: -->
<ng-template [ngIf]="isLoggedIn" [ngIfElse]="guestTpl">
  <div>Welcome back!</div>
</ng-template>
<ng-template #guestTpl><div>Please log in</div></ng-template>

<!-- *ngFor with all exported values -->
<li *ngFor="let item of items; index as i; first as isFirst; last as isLast; trackBy: trackById">
  {{ i }}: {{ item.name }}
</li>

<!-- *ngSwitch -->
<ng-container [ngSwitch]="status">
  <span *ngSwitchCase="'active'">Active</span>
  <span *ngSwitchCase="'inactive'">Inactive</span>
  <span *ngSwitchDefault>Unknown</span>
</ng-container>
```

---

### Q12. How do you create a custom structural directive? Explain TemplateRef and ViewContainerRef.

**Answer:**
A custom structural directive uses `TemplateRef` (the template to instantiate) and `ViewContainerRef` (the container to render into). The directive receives the template via `TemplateRef` injection and controls rendering through `ViewContainerRef.createEmbeddedView()` and `ViewContainerRef.clear()`. The `*` prefix in usage de-sugars into `[directiveName]` on an `ng-template`.

❌ **Wrong — using ElementRef to show/hide instead of structural manipulation:**
```typescript
@Directive({ selector: '[appUnless]' })
export class UnlessDirective {
  @Input() set appUnless(val: boolean) {
    this.el.nativeElement.style.display = val ? 'none' : '';
    // Wrong: element is still in DOM, not truly structural
  }
  constructor(private el: ElementRef) {}
}
```

✅ **Correct:**
```typescript
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({ selector: '[appUnless]' })
export class UnlessDirective {
  private hasView = false;

  constructor(
    private templateRef: TemplateRef<any>,
    private viewContainer: ViewContainerRef
  ) {}

  @Input() set appUnless(condition: boolean) {
    if (!condition && !this.hasView) {
      this.viewContainer.createEmbeddedView(this.templateRef);
      this.hasView = true;
    } else if (condition && this.hasView) {
      this.viewContainer.clear();
      this.hasView = false;
    }
  }
}

// Usage: <div *appUnless="isLoggedIn">Please log in</div>
```

---

### Q13. How do you create a custom attribute directive? What is exportAs and how is it used?

**Answer:**
An attribute directive changes the appearance or behavior of an existing element without altering the DOM structure. It uses `@Directive` with a selector typically in bracket notation. `exportAs` gives the directive a name so template references (`#ref="directiveName"`) can access the directive instance directly in the template, enabling parent components to call directive methods.

❌ **Wrong — hardcoding styles in directive, not reusable:**
```typescript
@Directive({ selector: '[appHighlight]' })
export class HighlightDirective {
  constructor(private el: ElementRef) {
    this.el.nativeElement.style.backgroundColor = 'yellow'; // Hardcoded, no input
  }
}
```

✅ **Correct with exportAs:**
```typescript
import { Directive, ElementRef, Input, HostListener } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  exportAs: 'appHighlight'
})
export class HighlightDirective {
  @Input('appHighlight') color: string = 'yellow';
  isHighlighted = false;

  constructor(private el: ElementRef) {}

  @HostListener('mouseenter') onEnter() {
    this.el.nativeElement.style.backgroundColor = this.color;
    this.isHighlighted = true;
  }

  @HostListener('mouseleave') onLeave() {
    this.el.nativeElement.style.backgroundColor = '';
    this.isHighlighted = false;
  }

  toggle(): void {
    this.isHighlighted ? this.onLeave() : this.onEnter();
  }
}

// Template usage with exportAs:
// <p [appHighlight]="'lightblue'" #hl="appHighlight">Hover me</p>
// <button (click)="hl.toggle()">Toggle</button>
```

---

### Q14. What is the difference between @HostBinding and @HostListener in directives? Give a real-world example of each.

**Answer:**
`@HostBinding` binds a host element's property, attribute, or class to a directive property. `@HostListener` registers an event listener on the host element. Together they allow a directive to react to host events and update host properties without touching the DOM imperatively. A real-world example is a form field directive that adds error classes and listens to blur events.

❌ **Wrong — imperatively querying and manipulating host DOM:**
```typescript
@Directive({ selector: '[appError]' })
export class ErrorDirective implements OnInit {
  ngOnInit() {
    this.el.nativeElement.classList.add('has-error');
    this.el.nativeElement.addEventListener('blur', () => { ... });
  }
}
```

✅ **Correct:**
```typescript
import { Directive, HostBinding, HostListener, Input } from '@angular/core';

@Directive({ selector: '[appValidField]' })
export class ValidFieldDirective {
  @Input() appValidField = true;

  @HostBinding('class.field-valid') get isValid() { return this.appValidField; }
  @HostBinding('class.field-invalid') get isInvalid() { return !this.appValidField; }
  @HostBinding('attr.aria-invalid') get ariaInvalid() { return !this.appValidField; }

  @HostListener('focus')
  onFocus(): void {
    console.log('Field focused, valid:', this.appValidField);
  }

  @HostListener('blur')
  onBlur(): void {
    console.log('Field blurred');
  }
}

// Usage: <input [appValidField]="form.get('email')?.valid" />
```

---

### Q15. How do you pass context to an ng-template? Explain $implicit and named context variables.

**Answer:**
When using `ngTemplateOutlet`, you can pass a context object. The `$implicit` key maps to the default template variable (used with `let-varName`). Named keys map to named template variables (used with `let-varName="keyName"`). This is how Angular's built-in directives like `*ngFor` expose `index`, `first`, `last`, etc., to the template.

❌ **Wrong — not passing context, template has no access to data:**
```html
<ng-template #itemTpl>
  <span>{{ item.name }}</span> <!-- item is undefined -->
</ng-template>
<ng-container *ngTemplateOutlet="itemTpl"></ng-container>
```

✅ **Correct:**
```html
<!-- Define template with context variables -->
<ng-template #itemTpl let-item let-idx="index" let-isLast="last">
  <div [class.last]="isLast">
    {{ idx }}: {{ item.name }}
  </div>
</ng-template>

<!-- Provide context -->
<ng-container *ngFor="let product of products; index as i; last as isLast">
  <ng-container *ngTemplateOutlet="itemTpl; context: { $implicit: product, index: i, last: isLast }">
  </ng-container>
</ng-container>
```

---

### Q16. What is the difference between a component and a directive in Angular?

**Answer:**
A component is a directive with a template — it creates its own view in the DOM. A directive modifies the behavior or appearance of an existing element without creating a new view. Components use `@Component` (which extends `@Directive`) and require a `template` or `templateUrl`. Directives use `@Directive`. You can only have one component per element, but multiple directives.

❌ **Wrong — creating a component when a directive is more appropriate:**
```typescript
// Overkill: using a component just to add tooltip behavior
@Component({
  selector: '[appTooltip]',
  template: `<ng-content></ng-content><div class="tooltip">{{text}}</div>`
})
export class TooltipComponent { @Input() text = ''; }
```

✅ **Correct:**
```typescript
// Use a directive to add tooltip behavior to any existing element
@Directive({ selector: '[appTooltip]' })
export class TooltipDirective implements OnDestroy {
  @Input('appTooltip') text = '';
  private tooltipEl: HTMLElement | null = null;

  @HostListener('mouseenter') show() {
    this.tooltipEl = document.createElement('div');
    this.tooltipEl.textContent = this.text;
    this.tooltipEl.className = 'tooltip';
    document.body.appendChild(this.tooltipEl);
  }

  @HostListener('mouseleave') hide() {
    this.tooltipEl?.remove();
    this.tooltipEl = null;
  }

  ngOnDestroy() { this.tooltipEl?.remove(); }
}
// <button [appTooltip]="'Save document'">Save</button>
```

---

### Q17. How do you apply multiple structural directives to the same element?

**Answer:**
Angular does not allow two structural directives on the same element because each one wraps the element in an `ng-template`, and nesting them creates ambiguity. The solution is to use `ng-container` to apply one directive and the host element for the other, or chain them on separate `ng-container` elements.

❌ **Wrong — two structural directives on same element (compile error):**
```html
<!-- ERROR: Can't have multiple template bindings on one element -->
<tr *ngFor="let row of rows" *ngIf="row.visible">
  <td>{{ row.name }}</td>
</tr>
```

✅ **Correct:**
```html
<!-- Use ng-container for the outer directive -->
<ng-container *ngFor="let row of rows">
  <tr *ngIf="row.visible">
    <td>{{ row.name }}</td>
  </tr>
</ng-container>

<!-- Or with nested ng-containers -->
<ng-container *ngIf="isTableVisible">
  <ng-container *ngFor="let row of rows">
    <tr *ngIf="row.active">
      <td>{{ row.name }}</td>
    </tr>
  </ng-container>
</ng-container>
```

---

### Q18. What is the NgClass and NgStyle directive? When should you use them vs class and style bindings?

**Answer:**
`NgClass` applies CSS classes conditionally using an object, array, or string. `NgStyle` applies inline styles conditionally. Direct class bindings (`[class.active]="condition"`) and style bindings (`[style.color]="value"`) are simpler and preferred for single classes/styles. Use `NgClass` and `NgStyle` when applying multiple classes/styles based on complex conditions.

❌ **Wrong — using NgClass for a single class (over-engineered):**
```html
<div [ngClass]="{'active': isActive}">Content</div>
<!-- Simpler alternatives exist -->
```

✅ **Correct — using the right tool for the job:**
```html
<!-- Single class: use class binding -->
<div [class.active]="isActive">Single class</div>

<!-- Single style: use style binding -->
<div [style.color]="textColor">Styled text</div>

<!-- Multiple classes: NgClass shines -->
<div [ngClass]="{
  'active': isActive,
  'disabled': isDisabled,
  'highlight': isHighlighted,
  'error': hasError
}">Multi-class element</div>

<!-- Multiple styles: NgStyle -->
<div [ngStyle]="{
  'color': textColor,
  'font-size.px': fontSize,
  'background-color': bgColor
}">Multi-style element</div>
```

---

### Q19. How do you write unit tests for a custom directive?

**Answer:**
Test directives by creating a simple host component in the test file that uses the directive, then compile it with `TestBed`. Query the host element or the directive instance via `fixture.debugElement.query`. Trigger events with `triggerEventHandler` and assert on DOM state or directive properties.

❌ **Wrong — not creating a host component, testing directive in isolation:**
```typescript
// Directives need a host element — can't test without one
const directive = new HighlightDirective(); // Missing ElementRef injection
```

✅ **Correct:**
```typescript
import { Component } from '@angular/core';
import { TestBed, ComponentFixture } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { HighlightDirective } from './highlight.directive';

@Component({
  template: `<p [appHighlight]="'red'">Test</p>`
})
class TestHostComponent {}

describe('HighlightDirective', () => {
  let fixture: ComponentFixture<TestHostComponent>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      declarations: [HighlightDirective, TestHostComponent]
    });
    fixture = TestBed.createComponent(TestHostComponent);
    fixture.detectChanges();
  });

  it('should highlight on mouseenter', () => {
    const p = fixture.debugElement.query(By.css('p'));
    p.triggerEventHandler('mouseenter', null);
    fixture.detectChanges();
    expect(p.nativeElement.style.backgroundColor).toBe('red');
  });
});
```

---

### Q20. What are standalone directives (Angular 14+) and how do they differ from module-based directives?

**Answer:**
Standalone directives (Angular 14+) include `standalone: true` in their `@Directive` decorator and do not need to be declared in an `NgModule`. They can be imported directly into standalone components or other NgModules. They reduce boilerplate and improve tree-shaking because each directive manages its own dependencies.

❌ **Wrong — forgetting to declare/import the directive, causing template errors:**
```typescript
// Module-based: forgot to add to NgModule declarations
@Directive({ selector: '[appFocus]' })
export class FocusDirective {}
// ERROR: 'appFocus' is not a known attribute
```

✅ **Correct — standalone directive:**
```typescript
import { Directive, HostListener, ElementRef } from '@angular/core';

@Directive({
  selector: '[appAutoFocus]',
  standalone: true  // No NgModule needed
})
export class AutoFocusDirective {
  constructor(private el: ElementRef) {}

  ngAfterViewInit() {
    this.el.nativeElement.focus();
  }
}

// Use directly in a standalone component:
@Component({
  standalone: true,
  imports: [AutoFocusDirective], // Import directly, no module
  template: `<input appAutoFocus placeholder="Auto-focused" />`
})
export class LoginComponent {}
```

---

# 3. Dependency Injection & Services

> 📚 Reference: https://angular.dev/guide/di
> 📚 Medium: https://medium.com/angular-in-depth/angular-dependency-injection-and-tree-shakeable-tokens-4588a8f70d5d

---

## 3.1 DI Fundamentals & Providers

### Q21. What is Dependency Injection in Angular? How does the injector hierarchy work?

**Answer:**
Dependency Injection (DI) is a design pattern where a class receives its dependencies from an external source rather than creating them. Angular has a hierarchical injector system: the root injector (created at bootstrap), module-level injectors, and component-level injectors. When a token is requested, Angular walks up the injector tree until it finds a provider. This hierarchy allows services to be scoped — a component-level service creates a new instance per component.

❌ **Wrong — manually instantiating a service (bypasses DI, no singleton behavior):**
```typescript
export class OrderComponent {
  private orderService = new OrderService(); // Not injectable, creates new instance each time
}
```

✅ **Correct:**
```typescript
import { Injectable, Component } from '@angular/core';

@Injectable({ providedIn: 'root' }) // Root injector — singleton across the app
export class OrderService {
  getOrders() { return []; }
}

@Component({
  selector: 'app-order',
  template: '',
  providers: [LocalOrderService] // Component-level — new instance per component
})
export class OrderComponent {
  constructor(
    private orderService: OrderService,      // Singleton from root
    private localService: LocalOrderService  // New instance for this component
  ) {}
}
```

```mermaid
graph TD
    A["🌍 Root Injector (providedIn: 'root')\nSingleton — one instance for entire app"] --> B["📦 Module Injector\nScoped to NgModule providers array"]
    B --> C["🧩 Component Injector\nNew instance per component (providers: [...])"]
    C --> D["👶 Child Component Injector\nInherits from parent, can override"]

    style A fill:#1565c0,color:#fff
    style B fill:#1976d2,color:#fff
    style C fill:#1e88e5,color:#fff
    style D fill:#42a5f5,color:#fff
```

> Token lookup walks **up** the tree — child first, then parent, then module, then root.

---

### Q22. What is the difference between providedIn: 'root', providedIn: 'platform', providing in a module, and providing in a component?

**Answer:**
`providedIn: 'root'` registers the service with the root injector — one instance for the entire app, tree-shakeable. `providedIn: 'platform'` creates a single instance shared across all Angular apps on the page (rare). Providing in a module (via `providers` array) scopes the service to that module's injector. Providing in a component creates a new instance per component instance and its children. Component-level providers are destroyed when the component is destroyed.

❌ **Wrong — providing a shared service at component level, causing multiple instances:**
```typescript
@Component({
  providers: [UserAuthService] // New instance every time — loses login state!
})
export class NavbarComponent {}
```

✅ **Correct:**
```typescript
// Root service (singleton, tree-shakeable)
@Injectable({ providedIn: 'root' })
export class AuthService { isLoggedIn = false; }

// Feature-scoped service (provided in lazy module)
@Injectable()
export class CartService {}

@NgModule({
  providers: [CartService] // Only available in this module's injector tree
})
export class ShopModule {}

// Component-scoped service (new instance per component)
@Injectable()
export class DialogService {}

@Component({
  providers: [DialogService] // Each instance gets its own DialogService
})
export class DialogComponent {}
```

---

### Q23. What are InjectionToken and when do you use them? How do you inject non-class values?

**Answer:**
`InjectionToken` provides a way to inject non-class values (strings, objects, functions, primitives) that can't be used as DI tokens since they have no unique class identity. They're also used for interface-based injection since TypeScript interfaces don't exist at runtime. `InjectionToken` is generic, type-safe, and supports tree-shaking via `providedIn` and `factory`.

❌ **Wrong — using a string token (no type safety, collisions possible):**
```typescript
providers: [{ provide: 'API_URL', useValue: 'https://api.example.com' }]
// inject('API_URL') — no type safety, string collision risk
```

✅ **Correct:**
```typescript
import { InjectionToken, inject } from '@angular/core';

// Define typed token
export const API_URL = new InjectionToken<string>('API_URL', {
  providedIn: 'root',
  factory: () => 'https://api.example.com' // tree-shakeable
});

export const APP_CONFIG = new InjectionToken<AppConfig>('APP_CONFIG');

// Provide in module
providers: [
  { provide: APP_CONFIG, useValue: { maxItems: 100, theme: 'dark' } }
]

// Inject in service (modern inject() function)
@Injectable({ providedIn: 'root' })
export class ApiService {
  private apiUrl = inject(API_URL);
  private config = inject(APP_CONFIG);
}

// Or via constructor
constructor(@Inject(API_URL) private apiUrl: string) {}
```

---

### Q24. Explain useClass, useFactory, useValue, and useExisting provider configurations.

**Answer:**
`useValue` provides a static value. `useClass` provides a class instance (different class can be provided for the same token — useful for mocking). `useFactory` provides a value returned by a factory function (can use `deps` for dependencies). `useExisting` creates an alias — both tokens resolve to the same instance (unlike `useClass` which creates a new instance).

❌ **Wrong — using useClass when useExisting is needed (creates two instances):**
```typescript
providers: [
  RealService,
  { provide: ServiceInterface, useClass: RealService } // TWO instances!
]
```

✅ **Correct:**
```typescript
// useValue: static config
{ provide: APP_TITLE, useValue: 'My App' }

// useClass: swap implementations
{ provide: LoggerService, useClass: environment.production ? ProdLogger : DevLogger }

// useFactory: dynamic computation with deps
{
  provide: HttpClient,
  useFactory: (backend: HttpBackend, interceptors: HttpInterceptor[]) => {
    return new HttpClient(backend);
  },
  deps: [HttpBackend, HTTP_INTERCEPTORS]
}

// useExisting: alias (same instance!)
providers: [
  RealService,
  { provide: ServiceAlias, useExisting: RealService } // Same instance
]
```

---

### Q25. What is the difference between providedIn: 'root' and providing in NgModule.providers?

**Answer:**
`providedIn: 'root'` registers the service directly on the service class — it is **tree-shakeable** (excluded from bundle if never injected) and creates one singleton for the entire app. NgModule `providers` array always bundles the service regardless of usage and creates an instance scoped to that module's injector. Prefer `providedIn: 'root'` for app-wide singletons.

❌ **Wrong — registering in NgModule providers (not tree-shakeable, risks multiple instances):**
```typescript
@NgModule({
  providers: [AnalyticsService] // always bundled even if unused
})
export class AppModule {}
```

✅ **Correct — tree-shakeable service:**
```typescript
@Injectable({ providedIn: 'root' })
export class AnalyticsService {
  track(event: string) { /* ... */ }
}
// If nothing ever injects AnalyticsService, it is excluded from the bundle
```

---

### Q26. What are multi-providers and when do you use them?

**Answer:**
Multi-providers allow multiple values to be registered for the same token using `multi: true`. All registered values are collected into an array. Angular's built-in `HTTP_INTERCEPTORS` token is a multi-provider — every interceptor you register is added to the array rather than replacing the previous one.

❌ **Wrong — registering an interceptor without multi: true (replaces all previous interceptors):**
```typescript
providers: [
  { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor }
  // Missing multi: true — replaces the entire interceptors list
]
```

✅ **Correct — multi: true accumulates all interceptors:**
```typescript
providers: [
  { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor,    multi: true },
  { provide: HTTP_INTERCEPTORS, useClass: LoggingInterceptor, multi: true },
  { provide: HTTP_INTERCEPTORS, useClass: CacheInterceptor,   multi: true }
]
// All three interceptors run in order for each request
```

---

# 4. Angular Modules & Standalone Components

> 📚 Reference: https://angular.dev/guide/ngmodules
> 📚 Standalone: https://angular.dev/guide/standalone-components

---

## 4.1 NgModule Architecture

### Q31. What is an NgModule and what are its four main metadata properties?

**Answer:**
An `NgModule` is a class decorated with `@NgModule` that organises a cohesive block of functionality. Its four main properties are: `declarations` (components, directives, pipes belonging to this module), `imports` (other modules whose exports are needed), `exports` (what this module makes available to importing modules), and `providers` (services registered in this module's injector). `bootstrap` is only used in the root module to specify the root component.

❌ **Wrong — declaring a component in multiple modules (compile error):**
```typescript
@NgModule({ declarations: [UserComponent] }) export class UsersModule {}
@NgModule({ declarations: [UserComponent] }) export class AdminModule {} // ERROR: duplicate declaration
```

✅ **Correct — declare once, export for reuse:**
```typescript
@NgModule({
  declarations: [UserCardComponent, UserAvatarComponent],
  imports:      [CommonModule],
  exports:      [UserCardComponent] // only export what others need
})
export class UsersModule {}

@NgModule({
  imports: [UsersModule] // gains access to UserCardComponent
})
export class AdminModule {}
```

```mermaid
flowchart TD
    A["@NgModule({ ... })"] --> B["declarations\nComponents, Directives, Pipes\nthat belong to this module"]
    A --> C["imports\nOther NgModules whose\nexported items are needed here"]
    A --> D["exports\nDeclarations this module\nmakes available to importers"]
    A --> E["providers\nServices registered in\nthis module's injector"]
    A --> F["bootstrap\nRoot component (AppModule only)"]

    B --> G["Registered in module's\ncompilation context"]
    C --> H["SharedModule, RouterModule,\nHttpClientModule, etc."]
    D --> I["Re-exported for use in\nother modules that import this one"]
    E --> J["Service instances scoped\nto this module's injector tree"]
    F --> K["Angular creates and inserts\nthis component into index.html"]

    style A fill:#c62828,color:#fff
    style B fill:#1565c0,color:#fff
    style C fill:#1b5e20,color:#fff
    style D fill:#4a148c,color:#fff
    style E fill:#e65100,color:#fff
    style F fill:#880e4f,color:#fff
```

---

### Q32. What is a standalone component (Angular 14+) and how does it differ from a module-based component?

**Answer:**
A standalone component uses `standalone: true` in `@Component` and manages its own imports directly — it does NOT need to be declared in an `NgModule`. It imports directives, pipes, and other components individually. Standalone is the recommended approach in Angular 17+ and enables better tree-shaking and simpler architecture.

❌ **Wrong — forgetting `standalone: true` and trying to import directly:**
```typescript
// Module-based component cannot be imported directly into another standalone component
@Component({ selector: 'app-card', template: '...' })
export class CardComponent {} // not standalone

@Component({
  standalone: true,
  imports: [CardComponent] // ERROR: CardComponent is not standalone
})
export class PageComponent {}
```

✅ **Correct — standalone component:**
```typescript
@Component({
  standalone: true,
  selector: 'app-card',
  imports: [NgClass, AsyncPipe],     // import what this template needs
  template: `<div [ngClass]="cls">{{ title }}</div>`
})
export class CardComponent {
  @Input() title = '';
  cls = 'card';
}

@Component({
  standalone: true,
  imports: [CardComponent, RouterLink], // use other standalone components directly
  template: `<app-card title="Hello" />`
})
export class PageComponent {}
```

---

### Q33. How do you bootstrap a standalone Angular application vs a module-based one?

**Answer:**
Module-based apps use `platformBrowserDynamic().bootstrapModule(AppModule)`. Standalone apps use `bootstrapApplication(AppComponent, { providers: [...] })` — no `AppModule` needed. Feature providers that were in `AppModule` (routing, HTTP, etc.) are passed directly to `bootstrapApplication` via provider functions like `provideRouter()`, `provideHttpClient()`.

❌ **Wrong — bootstrapping standalone component with deprecated module:**
```typescript
// main.ts — old pattern used for standalone component (still works but not recommended)
platformBrowserDynamic().bootstrapModule(AppModule); // AppModule just bootstraps AppComponent
```

✅ **Correct — fully standalone bootstrap:**
```typescript
// main.ts
import { bootstrapApplication }  from '@angular/platform-browser';
import { provideRouter }          from '@angular/router';
import { provideHttpClient }      from '@angular/common/http';
import { provideAnimations }      from '@angular/platform-browser/animations';
import { AppComponent }           from './app/app.component';
import { routes }                 from './app/app.routes';

bootstrapApplication(AppComponent, {
  providers: [
    provideRouter(routes),
    provideHttpClient(),
    provideAnimations(),
  ]
});
```

---

### Q34. What is the `forRoot()` / `forChild()` pattern and when is it used?

**Answer:**
`forRoot()` is a static method that returns a `ModuleWithProviders` object — it registers the module's services in the **root** injector exactly once. `forChild()` imports the module's declarations/directives without re-registering services, preventing duplicate singleton instances. `RouterModule` and `StoreModule` use this pattern. In standalone apps, use `provideRouter()` and `provideState()` instead.

❌ **Wrong — calling `forRoot` in a feature module (re-registers services, causes bugs):**
```typescript
@NgModule({
  imports: [RouterModule.forRoot(routes)] // should only be in AppModule
})
export class FeatureModule {}
```

✅ **Correct:**
```typescript
// AppModule — root: registers Router singleton
@NgModule({ imports: [RouterModule.forRoot(appRoutes)] })
export class AppModule {}

// FeatureModule — child: shares the same Router instance
@NgModule({ imports: [RouterModule.forChild(featureRoutes)] })
export class FeatureModule {}
```

---

### Q35. What is a lazy-loaded module and why does it improve initial load time?

**Answer:**
A lazy-loaded module is only downloaded and parsed when the user navigates to its route — not on initial app load. This reduces the initial bundle size, improving Time to Interactive. Angular uses dynamic `import()` to split the bundle at the router level. Standalone components lazy-load even more efficiently because they don't require a module wrapper.

❌ **Wrong — eagerly importing all feature modules in AppModule:**
```typescript
@NgModule({
  imports: [
    AdminModule,     // downloaded even if user never visits /admin
    ReportsModule,   // downloaded even for unauthenticated users
  ]
})
export class AppModule {}
```

✅ **Correct — lazy loading via router:**
```typescript
// app.routes.ts
export const routes: Routes = [
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule),
    canMatch: [AuthGuard]
  },
  {
    path: 'reports',
    loadComponent: () => import('./reports/reports.component').then(c => c.ReportsComponent)
    // loadComponent for standalone — no module wrapper needed
  }
];
```

```mermaid
flowchart TD
    A["User navigates to /admin"] --> B["Router matches path 'admin'"]
    B --> C{Module already loaded?}
    C -- Yes --> G["Activate route → render component"]
    C -- No --> D["Execute loadChildren / loadComponent\ndynamic import()"]
    D --> E["Browser downloads chunk file\nadmin.chunk.js"]
    E --> F["Angular registers lazy module\n+ creates child injector"]
    F --> G
    G --> H["Component rendered in router-outlet"]

    style A fill:#4caf50,color:#fff
    style E fill:#ff9800,color:#fff
    style H fill:#2196f3,color:#fff
```

---

# 5. Routing & Navigation

> 📚 Reference: https://angular.dev/guide/routing
> 📚 Guards: https://angular.dev/guide/routing/router-guards

---

## 5.1 Router Setup & Navigation

### Q36. How do you set up routing in Angular and navigate programmatically?

**Answer:**
Define routes as an array of `Route` objects and register them with `provideRouter()` (standalone) or `RouterModule.forRoot()` (module-based). Use `RouterLink` directive for template navigation and `Router.navigate()` or `Router.navigateByUrl()` for programmatic navigation. `[routerLinkActive]` applies a CSS class to the active link.

❌ **Wrong — using `location.href` for navigation (bypasses Angular router, loses state):**
```typescript
navigateToOrders() {
  window.location.href = '/orders'; // full page reload — loses Angular state
}
```

✅ **Correct:**
```typescript
// Route definition
export const routes: Routes = [
  { path: '',        component: HomeComponent },
  { path: 'orders',  component: OrdersComponent },
  { path: 'orders/:id', component: OrderDetailComponent },
  { path: '**',      component: NotFoundComponent } // wildcard last
];

// Template navigation
// <a routerLink="/orders" routerLinkActive="active">Orders</a>
// <a [routerLink]="['/orders', order.id]">View</a>

// Programmatic navigation
constructor(private router: Router) {}

goToOrder(id: string) {
  this.router.navigate(['/orders', id], {
    queryParams: { tab: 'details' }
  });
}

goBack() {
  this.router.navigateByUrl('/orders');
}
```

---

### Q37. What are route guards and what is the difference between `canActivate`, `canDeactivate`, and `canMatch`?

**Answer:**
`canActivate` prevents navigation to a route if the user is not authorised. `canDeactivate` prevents leaving a route (e.g., unsaved form changes — prompts the user). `canMatch` determines whether a route even matches — unlike `canActivate`, if it returns false the router continues to the next route rather than blocking. In Angular 15+, all guards can be written as simple functions instead of classes.

❌ **Wrong — injecting AuthService inside a component to guard navigation (not a real guard):**
```typescript
ngOnInit() {
  if (!this.auth.isLoggedIn) {
    this.router.navigate(['/login']); // too late — component already constructed
  }
}
```

✅ **Correct — functional guard (Angular 15+):**
```typescript
// auth.guard.ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService }   from './auth.service';

export const authGuard: CanActivateFn = (route, state) => {
  const auth   = inject(AuthService);
  const router = inject(Router);
  return auth.isLoggedIn()
    ? true
    : router.createUrlTree(['/login'], { queryParams: { returnUrl: state.url } });
};

// canDeactivate — prompt on unsaved changes
export const unsavedChangesGuard: CanDeactivateFn<EditFormComponent> = (component) =>
  component.isDirty() ? confirm('Discard unsaved changes?') : true;

// Route config
{ path: 'admin', component: AdminComponent, canActivate: [authGuard] },
{ path: 'edit',  component: EditFormComponent, canDeactivate: [unsavedChangesGuard] }
```

```mermaid
flowchart TD
    A["Navigation triggered\nrouter.navigate() / RouterLink"] --> B["canMatch guard\n(filter route candidates)"]
    B -- false --> Z["Try next matching route"]
    B -- true --> C["canActivate guard\n(authorize access to route)"]
    C -- false --> Y["Redirect / cancel navigation"]
    C -- true --> D["canActivateChild guard\n(authorize child routes)"]
    D -- false --> Y
    D -- true --> E["Resolve guard\n(pre-fetch data)"]
    E --> F["Activate route\ninstantiate/reuse Component"]
    F --> G["Component rendered\nin router-outlet"]
    G --> H{User navigates away?}
    H -- triggers --> I["canDeactivate guard\n(unsaved changes check)"]
    I -- false --> G
    I -- true --> A

    style A fill:#4caf50,color:#fff
    style Y fill:#f44336,color:#fff
    style G fill:#2196f3,color:#fff
```

---

### Q38. What is a route resolver and when should you use one?

**Answer:**
A resolver pre-fetches data **before** a route activates. The component receives data already loaded via `ActivatedRoute.snapshot.data`. Use resolvers when you want to avoid a partially loaded view, but avoid them when the data load is slow — they block navigation entirely. For most cases, loading in `ngOnInit` with a skeleton UI is better UX.

❌ **Wrong — resolver blocking navigation for slow API (user sees frozen browser):**
```typescript
// If the API takes 3 seconds, the URL doesn't change and nothing happens
// for 3 seconds — bad UX
resolve: { order: SlowOrderResolver }
```

✅ **Correct — resolver for fast, critical data; skeleton loader for slow data:**
```typescript
// order.resolver.ts (functional, Angular 15+)
export const orderResolver: ResolveFn<Order> = (route) => {
  const id      = route.paramMap.get('id')!;
  const service = inject(OrderService);
  return service.getOrder(id); // fast call — acceptable to block
};

// Route config
{ path: 'orders/:id', component: OrderDetailComponent, resolve: { order: orderResolver } }

// Component — data available synchronously
export class OrderDetailComponent {
  order = inject(ActivatedRoute).snapshot.data['order'] as Order;
}
```

---

### Q39. How do you read route parameters and query parameters in a component?

**Answer:**
Use `ActivatedRoute` to access route state. `snapshot.paramMap` is a one-time read (fine for non-reused routes). `paramMap` as Observable handles the case where the same component is reused with different params (e.g., navigating from order/1 to order/2 without recreating the component). `queryParamMap` works the same way for query parameters.

❌ **Wrong — reading params from snapshot in a reusable route (misses updates):**
```typescript
ngOnInit() {
  const id = this.route.snapshot.paramMap.get('id'); // stale if route reused
  this.load(id);
}
```

✅ **Correct — Observable for reused routes:**
```typescript
export class OrderDetailComponent implements OnInit, OnDestroy {
  private destroy$ = new Subject<void>();

  constructor(private route: ActivatedRoute, private svc: OrderService) {}

  ngOnInit() {
    this.route.paramMap.pipe(
      map(p => p.get('id')!),
      switchMap(id => this.svc.getOrder(id)), // cancels in-flight request on param change
      takeUntil(this.destroy$)
    ).subscribe(order => this.order = order);

    // Query params
    this.route.queryParamMap.pipe(takeUntil(this.destroy$))
      .subscribe(q => this.tab = q.get('tab') ?? 'overview');
  }

  ngOnDestroy() { this.destroy$.next(); this.destroy$.complete(); }
}
```

---

### Q40. What are child routes and how do you configure nested routing?

**Answer:**
Child routes render inside a `<router-outlet>` in the parent component's template. They are defined in the `children` property of a route. The parent component must have its own `<router-outlet>` as a slot for child components. Use child routes for tab-based UIs, dashboards with sub-pages, or wizard steps.

❌ **Wrong — no nested outlet, child route components render in the wrong place:**
```typescript
@Component({ template: `<div>Order Details</div>` }) // No <router-outlet>
export class OrderComponent {}
// Child routes can't render anywhere
```

✅ **Correct:**
```typescript
// Routes
{ path: 'orders/:id', component: OrderComponent, children: [
    { path: '',        redirectTo: 'overview', pathMatch: 'full' },
    { path: 'overview', component: OrderOverviewComponent },
    { path: 'items',    component: OrderItemsComponent },
    { path: 'history',  component: OrderHistoryComponent },
]}

// OrderComponent template — provides the slot
@Component({
  template: `
    <nav>
      <a routerLink="overview" routerLinkActive="active">Overview</a>
      <a routerLink="items"    routerLinkActive="active">Items</a>
      <a routerLink="history"  routerLinkActive="active">History</a>
    </nav>
    <router-outlet></router-outlet>  <!-- child renders here -->
  `
})
export class OrderComponent {}
```

---

# 6. Forms — Template-Driven & Reactive

> 📚 Reference: https://angular.dev/guide/forms
> 📚 Reactive: https://angular.dev/guide/forms/reactive-forms

---

## 6.1 Template-Driven Forms

### Q41. What are template-driven forms and when do you use them?

**Answer:**
Template-driven forms are declared in the HTML template using `ngModel` and Angular directives. They are driven by the DOM — Angular creates the form model implicitly. Simpler for small forms with minimal validation. Requires `FormsModule`. Use for simple contact or login forms; prefer reactive forms for complex, dynamic, or heavily validated forms.

❌ **Wrong — forgetting FormsModule, ngModel not found:**
```typescript
// Component
@Component({ imports: [], template: `<input [(ngModel)]="name">` })
// ERROR: ngModel is not a known element property — FormsModule not imported
```

✅ **Correct:**
```typescript
@Component({
  standalone: true,
  imports: [FormsModule],
  template: `
    <form #loginForm="ngForm" (ngSubmit)="onSubmit(loginForm)">
      <input name="email"    [(ngModel)]="model.email"    required email #emailRef="ngModel">
      <span *ngIf="emailRef.invalid && emailRef.touched">Valid email required</span>

      <input name="password" [(ngModel)]="model.password" required minlength="8">

      <button [disabled]="loginForm.invalid">Login</button>
    </form>
  `
})
export class LoginComponent {
  model = { email: '', password: '' };
  onSubmit(form: NgForm) {
    if (form.valid) console.log(form.value);
  }
}
```

---

## 6.2 Reactive Forms

### Q42. What are reactive forms? Explain FormGroup, FormControl, and FormArray.

**Answer:**
Reactive forms create the form model explicitly in TypeScript. `FormControl` represents a single field. `FormGroup` groups related controls. `FormArray` handles dynamic lists of controls. The template binds to the model via `formGroup`, `formControlName`, and `formArrayName` directives. Requires `ReactiveFormsModule`. Preferred for complex forms, dynamic fields, and unit testability.

❌ **Wrong — mutating form value directly instead of using patchValue/setValue:**
```typescript
this.form.controls['email'].value = 'new@email.com'; // doesn't trigger validation
```

✅ **Correct:**
```typescript
@Component({
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="orderForm" (ngSubmit)="submit()">
      <input formControlName="customerName">
      <span *ngIf="customerName.errors?.['required'] && customerName.touched">Required</span>

      <div formArrayName="items">
        <div *ngFor="let item of items.controls; let i = index" [formGroupName]="i">
          <input formControlName="product">
          <input formControlName="qty" type="number">
        </div>
      </div>
      <button type="button" (click)="addItem()">Add Item</button>
      <button [disabled]="orderForm.invalid">Submit</button>
    </form>
  `
})
export class OrderFormComponent {
  orderForm = new FormGroup({
    customerName: new FormControl('', [Validators.required, Validators.minLength(3)]),
    items: new FormArray([this.createItem()])
  });

  get customerName() { return this.orderForm.get('customerName')!; }
  get items()        { return this.orderForm.get('items') as FormArray; }

  createItem() {
    return new FormGroup({
      product: new FormControl('', Validators.required),
      qty:     new FormControl(1,  [Validators.required, Validators.min(1)])
    });
  }

  addItem() { this.items.push(this.createItem()); }

  submit() {
    if (this.orderForm.valid) console.log(this.orderForm.value);
  }
}
```

---

### Q43. How do you create custom validators for reactive forms?

**Answer:**
A validator is a function that takes an `AbstractControl` and returns `ValidationErrors | null`. Synchronous validators return immediately. Async validators return `Observable<ValidationErrors | null>` or a `Promise`. Apply them as the second (sync) or third (async) argument to `FormControl`, or as the second argument to `FormGroup` for cross-field validation.

❌ **Wrong — validating in the component instead of a reusable validator:**
```typescript
submit() {
  if (this.form.value.password !== this.form.value.confirm) {
    this.error = 'Passwords must match'; // not reactive, not declarative
  }
}
```

✅ **Correct — reusable validators:**
```typescript
// sync validator
export function noSpacesValidator(control: AbstractControl): ValidationErrors | null {
  return control.value?.includes(' ')
    ? { noSpaces: 'Value must not contain spaces' }
    : null;
}

// cross-field group validator
export function passwordMatchValidator(group: AbstractControl): ValidationErrors | null {
  const pw  = group.get('password')?.value;
  const conf = group.get('confirm')?.value;
  return pw !== conf ? { passwordMismatch: true } : null;
}

// async validator — check username availability
export function usernameExistsValidator(svc: UserService): AsyncValidatorFn {
  return (control: AbstractControl): Observable<ValidationErrors | null> =>
    control.valueChanges.pipe(
      debounceTime(400),
      take(1),
      switchMap(val => svc.checkUsername(val)),
      map(taken => taken ? { usernameTaken: true } : null)
    );
}

// Usage:
this.form = new FormGroup({
  username: new FormControl('', [Validators.required, noSpacesValidator],
                                [usernameExistsValidator(this.userSvc)]),
  password: new FormControl('', Validators.required),
  confirm:  new FormControl('', Validators.required),
}, { validators: passwordMatchValidator });
```

---

### Q44. What is `ControlValueAccessor` and when do you implement it?

**Answer:**
`ControlValueAccessor` (CVA) is an interface that bridges a custom UI component with Angular forms — both template-driven and reactive. Implement it when building a custom form control (date picker, phone input, star rating) so it integrates seamlessly with `ngModel` and `formControlName`. You must implement `writeValue`, `registerOnChange`, `registerOnTouched`, and optionally `setDisabledState`, and provide `NG_VALUE_ACCESSOR`.

❌ **Wrong — custom component with @Input/@Output that can't be used with reactive forms:**
```typescript
// Works for simple data binding but doesn't integrate with form validation
@Component({ selector: 'app-rating' })
export class RatingComponent {
  @Input() value = 0;
  @Output() valueChange = new EventEmitter<number>();
}
// Can't use: <app-rating formControlName="rating"> — not a ControlValueAccessor
```

✅ **Correct — ControlValueAccessor:**
```typescript
@Component({
  selector: 'app-star-rating',
  template: `<span *ngFor="let s of stars; let i=index"
               (click)="setRating(i+1)">{{ i < _value ? '★' : '☆' }}</span>`,
  providers: [{ provide: NG_VALUE_ACCESSOR, useExisting: StarRatingComponent, multi: true }]
})
export class StarRatingComponent implements ControlValueAccessor {
  stars = [1, 2, 3, 4, 5];
  _value = 0;
  private onChange  = (_: number) => {};
  private onTouched = ()          => {};

  writeValue(value: number) { this._value = value ?? 0; }
  registerOnChange(fn: (v: number) => void)  { this.onChange  = fn; }
  registerOnTouched(fn: () => void)          { this.onTouched = fn; }
  setDisabledState(disabled: boolean)        { /* toggle disabled styling */ }

  setRating(rating: number) {
    this._value = rating;
    this.onChange(rating);
    this.onTouched();
  }
}

// Usage — works with both reactive and template-driven forms:
// <app-star-rating formControlName="rating"></app-star-rating>
// <app-star-rating [(ngModel)]="model.rating"></app-star-rating>
```

---

## 6.4 Form Validation Patterns

### Q44b. How do you display validation errors in Angular reactive forms?

**Answer:**
Access a control via `form.controls.fieldName` or `form.get('field')` and check its `errors` object combined with `touched` or `dirty` — this prevents showing errors before the user has interacted. Built-in validators come from the `Validators` class. On submit, call `markAllAsTouched()` to reveal every error at once. Each control exposes status flags: `valid`, `invalid`, `pending`, `pristine`, `dirty`, `touched`, `untouched`.

❌ **Wrong — errors shown immediately on page load:**
```html
<input formControlName="email">
<span *ngIf="form.get('email')?.invalid">Email is required</span>
```

✅ **Correct — show errors only after interaction, reveal all on submit:**
```html
<form [formGroup]="form" (ngSubmit)="submit()">
  <div>
    <label for="email">Email</label>
    <input id="email" formControlName="email" [class.is-invalid]="emailInvalid">
    <div *ngIf="emailInvalid" class="error">
      <span *ngIf="email.errors?.['required']">Email is required.</span>
      <span *ngIf="email.errors?.['email']">Enter a valid email address.</span>
    </div>
  </div>

  <div>
    <label for="password">Password</label>
    <input id="password" type="password" formControlName="password">
    <div *ngIf="password.touched && password.invalid" class="error">
      <span *ngIf="password.errors?.['required']">Password is required.</span>
      <span *ngIf="password.errors?.['minlength']">
        Minimum {{ password.errors?.['minlength'].requiredLength }} characters.
      </span>
    </div>
  </div>

  <!-- Cross-field group-level error -->
  <div *ngIf="form.errors?.['passwordMismatch'] && form.touched" class="error">
    Passwords do not match.
  </div>

  <button type="submit" [disabled]="form.invalid">Register</button>
</form>
```

```typescript
@Component({ standalone: true, imports: [ReactiveFormsModule] })
export class RegisterComponent {
  form = new FormGroup({
    email:    new FormControl('', [Validators.required, Validators.email]),
    password: new FormControl('', [Validators.required, Validators.minLength(8)]),
    confirm:  new FormControl('', Validators.required),
  }, { validators: passwordMatchValidator });

  // Typed getters avoid repeated form.get() calls in template
  get email()    { return this.form.controls.email; }
  get password() { return this.form.controls.password; }

  get emailInvalid() {
    return this.email.invalid && (this.email.dirty || this.email.touched);
  }

  submit() {
    if (this.form.invalid) {
      this.form.markAllAsTouched(); // show all errors at once
      return;
    }
    console.log(this.form.value);
  }
}
```

**Built-in validators quick reference:**

| Validator | Usage | Error key |
|---|---|---|
| `required` | `Validators.required` | `errors?.['required']` |
| `minLength(n)` | `Validators.minLength(3)` | `errors?.['minlength'].requiredLength` |
| `maxLength(n)` | `Validators.maxLength(100)` | `errors?.['maxlength']` |
| `email` | `Validators.email` | `errors?.['email']` |
| `pattern(rx)` | `Validators.pattern(/^\d+$/)` | `errors?.['pattern']` |
| `min(n)` | `Validators.min(0)` | `errors?.['min'].min` |
| `max(n)` | `Validators.max(100)` | `errors?.['max'].max` |

**Template-driven form validation** — uses directive-based validators and `#ref="ngModel"`:
```html
<form #f="ngForm" (ngSubmit)="f.valid && submit()">
  <input name="email" ngModel required email #emailRef="ngModel">
  <div *ngIf="emailRef.invalid && emailRef.touched">
    <span *ngIf="emailRef.errors?.['required']">Required.</span>
    <span *ngIf="emailRef.errors?.['email']">Invalid email.</span>
  </div>
  <button type="submit">Submit</button>
</form>
```

---

# 7. Change Detection & Performance

> 📚 Reference: https://angular.dev/guide/change-detection
> 📚 Signals: https://angular.dev/guide/signals

---

## 7.1 Change Detection Strategies

### Q45. What is Angular's default change detection and what is the `OnPush` strategy?

**Answer:**
Angular's **Default** strategy checks every component in the tree on every change detection cycle — triggered by any event, timer, or HTTP response. **OnPush** limits checks to when: an `@Input` reference changes, an event originates from the component or its descendants, the `async` pipe unwraps a new value, or `ChangeDetectorRef.markForCheck()` is called. OnPush dramatically reduces unnecessary checks in large trees.

❌ **Wrong — Default change detection in a large list component that receives frequent data:**
```typescript
@Component({
  // no changeDetection specified = ChangeDetectionStrategy.Default
  template: `<div *ngFor="let item of items">{{ item.price | currency }}</div>`
})
export class PriceListComponent {
  @Input() items: Product[] = [];
  // Every click anywhere in the app triggers checking ALL items — very expensive
}
```

✅ **Correct — OnPush with immutable data:**
```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<div *ngFor="let item of items; trackBy: trackById">
    {{ item.price | currency }}
  </div>`
})
export class PriceListComponent {
  @Input() items: Product[] = []; // only checked when reference changes

  // Trigger update by providing NEW array reference, not mutating:
  // this.items = [...this.items, newItem]; ✅
  // this.items.push(newItem);             ❌ (same reference, OnPush won't detect)

  trackById(_: number, item: Product) { return item.id; }
}
```

```mermaid
flowchart TD
    A["Zone.js patches async APIs\n(setTimeout, XHR, Promises, DOM events)"] --> B["Async event completes\n(HTTP response, click, timer)"]
    B --> C["Zone.js notifies Angular\nonMicrotaskEmpty / onStable"]
    C --> D["Change Detection cycle starts\nat root component"]

    D --> E{Component strategy?}

    E -- Default --> F["Check ALL components\nin the subtree"]
    F --> G["Update bindings in template\nif values changed"]

    E -- OnPush --> H{Trigger condition?}
    H -- "@Input reference changed\nOR event from component\nOR async pipe emits\nOR markForCheck() called" --> I["Check this component\nand mark ancestors dirty"]
    H -- None --> J["Skip component subtree\n✅ performance win"]

    G --> K["DOM updated"]
    I --> K

    style A fill:#ff9800,color:#fff
    style F fill:#f44336,color:#fff
    style J fill:#4caf50,color:#fff
    style K fill:#2196f3,color:#fff
```

---

### Q46. When do you use `ChangeDetectorRef` methods: `markForCheck`, `detectChanges`, and `detach`?

**Answer:**
`markForCheck()` marks the component and ancestors for checking on the next CD cycle — use with OnPush when you push state changes outside Angular's zone (WebSocket, worker message). `detectChanges()` immediately runs CD on this component and its subtree — useful in unit tests or after manual DOM manipulation. `detach()` completely removes the component from CD — use for high-frequency data (charts) that manage their own rendering.

❌ **Wrong — calling detectChanges in a tight loop (performance bomb):**
```typescript
onMessage(data: any) {
  this.data = data;
  this.cdr.detectChanges(); // called 60 times/second — hammers CD
}
```

✅ **Correct — throttle updates and use markForCheck:**
```typescript
@Component({ changeDetection: ChangeDetectionStrategy.OnPush })
export class LiveChartComponent implements OnInit, OnDestroy {
  constructor(private cdr: ChangeDetectorRef, private ws: WebSocketService) {}

  ngOnInit() {
    this.ws.messages$.pipe(
      throttleTime(100), // max 10 updates/sec
      takeUntil(this.destroy$)
    ).subscribe(data => {
      this.chartData = data;
      this.cdr.markForCheck(); // schedule one CD pass ✅
    });
  }
}
```

---

## 7.2 Angular Signals (Angular 16/17+)

### Q47. What are Angular Signals and how do they differ from RxJS Observables?

**Answer:**
A `signal` is a reactive primitive that holds a value and notifies consumers when the value changes. Unlike Observables, signals are **synchronous**, always have a current value (no subscription needed to read), and integrate directly with Angular's change detection — `signal()` tells Angular exactly which template expressions to re-evaluate, enabling **fine-grained reactivity** without zone.js. Signals are simpler for local state; Observables excel for async streams, event pipelines, and complex operators.

❌ **Wrong — using a BehaviorSubject where a signal is simpler:**
```typescript
export class CounterComponent {
  private _count$ = new BehaviorSubject(0);
  count$ = this._count$.asObservable();

  increment() { this._count$.next(this._count$.value + 1); }
  // Template: {{ count$ | async }} — needs async pipe, subscription, etc.
}
```

✅ **Correct — signal for simple local state:**
```typescript
import { signal, computed, effect } from '@angular/core';

@Component({
  template: `
    <p>Count: {{ count() }}</p>
    <p>Double: {{ double() }}</p>
    <button (click)="increment()">+</button>
    <button (click)="reset()">Reset</button>
  `
})
export class CounterComponent {
  count  = signal(0);                       // writable signal
  double = computed(() => this.count() * 2); // derived signal — auto-updates

  constructor() {
    effect(() => {
      console.log(`Count changed to ${this.count()}`); // runs on every count change
    });
  }

  increment() { this.count.update(c => c + 1); } // update via function
  reset()     { this.count.set(0); }             // set to a specific value
}
```

---

### Q48. What are `computed()` and `effect()` in Angular Signals?

**Answer:**
`computed()` creates a **derived, read-only signal** that recalculates only when its dependencies change — it is memoised. `effect()` runs a **side-effect function** whenever any signal it reads changes — use for logging, localStorage sync, or external library updates. Never modify signals inside an `effect` (causes infinite loops). Effects are automatically cleaned up when the component is destroyed.

❌ **Wrong — recomputing derived values manually in every update:**
```typescript
items = signal<Product[]>([]);
total = 0; // plain variable, not reactive

add(p: Product) {
  this.items.update(i => [...i, p]);
  this.total = this.items().reduce((s, i) => s + i.price, 0); // manual sync
}
// If items changes from anywhere else, total is stale
```

✅ **Correct — computed is always consistent:**
```typescript
import { signal, computed, effect } from '@angular/core';

export class CartComponent {
  items  = signal<Product[]>([]);
  total  = computed(() => this.items().reduce((s, i) => s + i.price, 0));
  count  = computed(() => this.items().length);
  taxed  = computed(() => this.total() * 1.18);

  constructor() {
    effect(() => {
      // Syncs to localStorage whenever items changes — runs automatically
      localStorage.setItem('cart', JSON.stringify(this.items()));
    });
  }

  add(p: Product)    { this.items.update(list => [...list, p]); }
  remove(id: string) { this.items.update(list => list.filter(p => p.id !== id)); }
}
```

---

### Q49. What is `toSignal()` and `toObservable()` in Angular? How do you bridge Signals and RxJS?

**Answer:**
`toSignal(observable$)` converts an Observable to a signal — the signal always holds the latest emitted value. `toObservable(signal)` converts a signal back to an Observable. They bridge the reactive primitives. `toSignal` automatically subscribes and unsubscribes within the injection context, eliminating the need for `async` pipe or manual subscription management.

❌ **Wrong — manually subscribing to an Observable in a signal-based component:**
```typescript
users$  = this.http.get<User[]>('/api/users');
users: User[] = [];
ngOnInit() { this.users$.subscribe(u => this.users = u); } // manual cleanup needed
```

✅ **Correct — toSignal bridges Observable to signal:**
```typescript
import { toSignal, toObservable } from '@angular/core/rxjs-interop';

@Component({
  template: `
    <div *ngFor="let user of users()">{{ user.name }}</div>
    <p *ngIf="users.isLoading()">Loading...</p>
  `
})
export class UserListComponent {
  private svc = inject(UserService);

  // Observable → Signal: auto-subscribes and cleans up
  users = toSignal(this.svc.getUsers(), { initialValue: [] as User[] });

  // Signal → Observable (for operators):
  searchTerm = signal('');
  results    = toSignal(
    toObservable(this.searchTerm).pipe(
      debounceTime(300),
      switchMap(term => this.svc.search(term))
    ),
    { initialValue: [] as User[] }
  );
}
```

---

## 7.3 Angular 17+ Control Flow & Deferrable Views

### Q50. What are the built-in control flow blocks (@if, @for, @switch) introduced in Angular 17?

**Answer:**
Angular 17 introduced a new template syntax that replaces `*ngIf`, `*ngFor`, and `*ngSwitch` structural directives. The new `@if`, `@for`, and `@switch` blocks are **built into the Angular compiler** — no import required. `@for` requires a `track` expression (replaces `trackBy`). They improve performance (no extra DOM nodes), readability, and enable better type-narrowing in templates.

❌ **Old approach — structural directives (still valid but deprecated in favour of new syntax):**
```html
<!-- Requires CommonModule or NgIf/NgFor imports -->
<div *ngIf="user; else loading">{{ user.name }}</div>
<ng-template #loading>Loading...</ng-template>

<ul>
  <li *ngFor="let item of items; trackBy: trackById">{{ item.name }}</li>
</ul>

<ng-container [ngSwitch]="status">
  <span *ngSwitchCase="'active'">Active</span>
  <span *ngSwitchDefault>Unknown</span>
</ng-container>
```

✅ **New control flow (Angular 17+) — no imports needed:**
```html
<!-- @if with @else and type narrowing -->
@if (user) {
  <p>{{ user.name }}</p>     <!-- user is narrowed to non-null here -->
} @else if (isLoading) {
  <app-spinner />
} @else {
  <p>Not found</p>
}

<!-- @for with required track -->
@for (item of items; track item.id) {
  <li>{{ item.name }}</li>
} @empty {
  <li>No items found</li>    <!-- @empty block for empty collections -->
}

<!-- @switch -->
@switch (status) {
  @case ('active')   { <span class="green">Active</span> }
  @case ('inactive') { <span class="red">Inactive</span> }
  @default           { <span>Unknown</span> }
}
```

---

### Q51. What is `@defer` and how does it enable deferrable views?

**Answer:**
`@defer` (Angular 17+) lazily loads a component's template chunk only when a trigger condition is met. This defers JavaScript download and parsing, improving initial page load. Triggers include `on idle` (browser idle), `on viewport` (element enters viewport), `on interaction` (user clicks/focusses), `on timer(n)`, and `when condition`. `@placeholder` shows content before loading; `@loading` shows during download; `@error` shows on failure.

❌ **Wrong — eagerly bundling and rendering heavy components on page load:**
```html
<!-- HeavyChartComponent is downloaded even if user never scrolls to it -->
<app-heavy-chart [data]="data"></app-heavy-chart>
```

✅ **Correct — defer heavy components until needed:**
```html
<!-- Defer until viewport — chart only downloaded when scrolled into view -->
@defer (on viewport) {
  <app-heavy-chart [data]="data" />
} @placeholder {
  <div class="chart-placeholder">📊 Chart loading...</div>
} @loading (minimum 200ms) {
  <app-spinner />
} @error {
  <p>Chart failed to load</p>
}

<!-- Defer until browser is idle — non-critical components -->
@defer (on idle) {
  <app-recommendations />
}

<!-- Defer until user interacts with the trigger element -->
@defer (on interaction(triggerRef)) {
  <app-comments />
} @placeholder {
  <button #triggerRef>Load Comments</button>
}

<!-- Conditional defer -->
@defer (when isLoggedIn) {
  <app-user-dashboard />
}
```

---

# 8. Pipes

> 📚 Reference: https://angular.dev/guide/pipes

---

## 8.1 Built-in & Custom Pipes

### Q52. What are the most commonly used built-in Angular pipes?

**Answer:**
`date`, `currency`, `number`, `percent`, `uppercase`/`lowercase`/`titlecase`, `json` (debugging), `slice`, `keyvalue` (object to key-value pairs), `async` (subscribes to Observable or Promise), and `i18nPlural`/`i18nSelect`. The `async` pipe is the most important — it handles subscription and unsubscription automatically, preventing memory leaks.

❌ **Wrong — manually subscribing to an Observable in the component (memory leak risk):**
```typescript
users: User[] = [];
ngOnInit() {
  this.userSvc.getUsers().subscribe(u => this.users = u); // must unsubscribe manually
}
// Template: {{ users | json }}
```

✅ **Correct — async pipe manages the subscription:**
```html
<!-- Template — async pipe subscribes and unsubscribes automatically -->
@if (users$ | async; as users) {
  @for (user of users; track user.id) {
    <div>{{ user.name | titlecase }} — {{ user.joinDate | date:'mediumDate' }}</div>
    <div>{{ user.salary | currency:'USD':'symbol':'1.0-0' }}</div>
    <div>{{ user.score | number:'1.1-2' }}%</div>
  }
}
```

---

### Q53. How do you create a custom pipe? What is the difference between pure and impure pipes?

**Answer:**
A pure pipe (default) recalculates **only when the input reference changes** — Angular caches the result. An impure pipe recalculates on **every change detection cycle** regardless of input change. Impure pipes are expensive — use them only when inputs are mutable objects that change internally (e.g., filtering a mutable array). Always prefer immutable data patterns + pure pipes.

❌ **Wrong — impure pipe on a large list triggers on every keypress:**
```typescript
@Pipe({ name: 'filter', pure: false }) // impure — runs EVERY CD cycle
export class FilterPipe implements PipeTransform {
  transform(items: Product[], term: string) {
    return items.filter(p => p.name.includes(term)); // called 100s of times/second
  }
}
```

✅ **Correct — pure pipe with immutable filtering:**
```typescript
// Pure custom pipe (default)
@Pipe({ name: 'truncate', standalone: true })
export class TruncatePipe implements PipeTransform {
  transform(value: string, limit = 100, suffix = '…'): string {
    if (!value || value.length <= limit) return value;
    return value.substring(0, limit).trimEnd() + suffix;
  }
}

// Usage
// {{ product.description | truncate:50 }}
// {{ longText | truncate:200:'... read more' }}

// For filtering — filter in the component, not a pipe:
@Component({ template: `@for (p of filteredProducts(); track p.id) { ... }` })
export class ProductListComponent {
  private products = signal<Product[]>([]);
  filter = signal('');
  filteredProducts = computed(() =>
    this.products().filter(p => p.name.toLowerCase().includes(this.filter().toLowerCase()))
  );
}
```

---

# 9. HTTP & Interceptors

> 📚 Reference: https://angular.dev/guide/http
> 📚 Interceptors: https://angular.dev/guide/http/interceptors

---

## 9.1 HttpClient

### Q54. How do you use `HttpClient` for GET, POST, PUT, and DELETE requests?

**Answer:**
`HttpClient` is Angular's HTTP service. Methods return cold Observables — they only execute when subscribed. Always provide a typed generic parameter for type safety. For error handling, use `catchError`. For loading states, use `finalize`. Register `provideHttpClient()` in your app providers (standalone) or import `HttpClientModule` (module-based).

❌ **Wrong — ignoring error handling and type safety:**
```typescript
getData() {
  return this.http.get('/api/orders'); // untyped any
}
// If request fails, Observable errors and crashes subscribers
```

✅ **Correct — typed, with error handling:**
```typescript
@Injectable({ providedIn: 'root' })
export class OrderService {
  private http = inject(HttpClient);
  private baseUrl = '/api/orders';

  getAll(): Observable<Order[]> {
    return this.http.get<Order[]>(this.baseUrl).pipe(
      catchError(this.handleError)
    );
  }

  getById(id: string): Observable<Order> {
    return this.http.get<Order>(`${this.baseUrl}/${id}`);
  }

  create(order: CreateOrderDto): Observable<Order> {
    return this.http.post<Order>(this.baseUrl, order);
  }

  update(id: string, dto: UpdateOrderDto): Observable<Order> {
    return this.http.put<Order>(`${this.baseUrl}/${id}`, dto);
  }

  delete(id: string): Observable<void> {
    return this.http.delete<void>(`${this.baseUrl}/${id}`);
  }

  private handleError(err: HttpErrorResponse): Observable<never> {
    const msg = err.status === 0
      ? 'Network error — check your connection'
      : `Server error ${err.status}: ${err.message}`;
    return throwError(() => new Error(msg));
  }
}
```

---

### Q55. What are HTTP interceptors and how do you create a functional interceptor (Angular 15+)?

**Answer:**
Interceptors intercept every `HttpRequest` and `HttpResponse` to add cross-cutting behaviour: auth tokens, logging, error handling, loading spinners. Angular 15+ supports **functional interceptors** — a plain function instead of a class, compatible with standalone apps. Registered via `withInterceptors()` in `provideHttpClient()`.

❌ **Wrong — setting auth token per request in every service method:**
```typescript
getOrders() {
  const token = this.auth.getToken();
  const headers = new HttpHeaders({ Authorization: `Bearer ${token}` });
  return this.http.get<Order[]>('/api/orders', { headers }); // repeated everywhere
}
```

✅ **Correct — functional interceptors for cross-cutting concerns:**
```typescript
// auth.interceptor.ts
import { HttpInterceptorFn, HttpErrorResponse } from '@angular/common/http';
import { inject } from '@angular/core';
import { catchError, throwError } from 'rxjs';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth  = inject(AuthService);
  const token = auth.getToken();

  const authReq = token
    ? req.clone({ headers: req.headers.set('Authorization', `Bearer ${token}`) })
    : req;

  return next(authReq);
};

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router);
  return next(req).pipe(
    catchError((err: HttpErrorResponse) => {
      if (err.status === 401) router.navigate(['/login']);
      if (err.status === 403) router.navigate(['/forbidden']);
      return throwError(() => err);
    })
  );
};

export const loadingInterceptor: HttpInterceptorFn = (req, next) => {
  const loading = inject(LoadingService);
  loading.show();
  return next(req).pipe(finalize(() => loading.hide()));
};

// Registration (standalone):
bootstrapApplication(AppComponent, {
  providers: [
    provideHttpClient(
      withInterceptors([authInterceptor, errorInterceptor, loadingInterceptor])
    )
  ]
});
```

```mermaid
sequenceDiagram
    participant C as Component
    participant A as authInterceptor
    participant E as errorInterceptor
    participant L as loadingInterceptor
    participant S as HTTP Server

    C->>A: HttpRequest (original)
    Note over A: Clone request, add Auth token
    A->>E: HttpRequest (with token)
    Note over E: Pass through (outgoing)
    E->>L: HttpRequest (with token)
    Note over L: loading.show()
    L->>S: HttpRequest sent to server

    S-->>L: HttpResponse
    Note over L: loading.hide() via finalize()
    L-->>E: HttpResponse
    Note over E: Check for 401/403, redirect if needed
    E-->>A: HttpResponse
    Note over A: Pass through (incoming)
    A-->>C: HttpResponse delivered
```

---

### Q56. How do you handle HTTP errors globally and retry failed requests?

**Answer:**
Use `catchError` to handle errors per-request or an interceptor for global handling. Use `retry()` or `retryWhen()` for automatic retry with exponential backoff. For idempotent GET requests, retry up to 3 times. Never retry POST/DELETE blindly — could duplicate mutations.

❌ **Wrong — swallowing errors silently:**
```typescript
getData() {
  return this.http.get('/api/data').pipe(
    catchError(() => of([]))  // returns empty, user has no idea what failed
  );
}
```

✅ **Correct — retry idempotent requests, surface errors clearly:**
```typescript
import { retry, catchError, throwError, timer } from 'rxjs';

getOrders(): Observable<Order[]> {
  return this.http.get<Order[]>('/api/orders').pipe(
    retry({
      count: 3,
      delay: (error, retryCount) => {
        if (error.status === 404) throwError(() => error); // don't retry 404
        return timer(1000 * retryCount); // 1s, 2s, 3s exponential backoff
      }
    }),
    catchError((err: HttpErrorResponse) => {
      this.notificationSvc.error(`Failed to load orders: ${err.message}`);
      return throwError(() => err); // re-throw for component to handle if needed
    })
  );
}
```

---

# 10. Angular Compilation, Build & Optimization

> 📚 Reference: https://angular.dev/tools/cli/build
> 📚 AOT: https://angular.dev/tools/cli/aot-compiler

---

## 10.1 Compilation

### Q57. What is AOT (Ahead-of-Time) compilation and why is it the default?

**Answer:**
AOT compiles Angular templates at **build time** into optimised JavaScript. JIT (Just-in-Time) compiled at runtime in the browser. AOT benefits: smaller bundle (Angular compiler not shipped), faster startup (no compile step at runtime), earlier template error detection (build fails instead of runtime error), and better tree-shaking. AOT is the default since Angular 9 (Ivy).

❌ **Wrong — using JIT in production (larger bundle, slower startup, late error detection):**
```json
// angular.json — disabling AOT
"configurations": {
  "production": { "aot": false }
}
// Template errors only surface at runtime in users' browsers
```

✅ **Correct — AOT is default; common AOT-compatibility rules:**
```typescript
// ✅ DOM access must be done through Angular, not directly (breaks SSR + AOT):
// ❌ document.getElementById('btn').click();
// ✅ Use @ViewChild + ElementRef or Renderer2 instead

// ✅ Exported functions in templates must be pure and exportable:
// ❌ Template: {{ this.privateMethod() }} — private methods not accessible in AOT
// ✅ Template: {{ publicMethod() }} — use public methods or pipes

// ✅ Dynamic component types must be known at compile time for tree-shaking:
import { AdminComponent } from './admin.component'; // static import ✅
// import(path) // only for lazy routes, not arbitrary dynamic types
```

---

### Q58. What are the key strategies for reducing Angular bundle size?

**Answer:**
Reduce bundle size with: lazy loading routes and components, standalone components (better tree-shaking than NgModules), `@defer` for heavy third-party components, avoiding importing entire libraries (import only what you use), enabling production mode (minification, tree-shaking), using `ng build --configuration production`, and analysing the bundle with `source-map-explorer` or `webpack-bundle-analyzer`.

❌ **Wrong — importing entire icon library:**
```typescript
import { MatIconModule } from '@angular/material/icon';
import * as Icons from '@fortawesome/free-solid-svg-icons'; // entire icon pack
```

✅ **Correct — targeted imports and lazy loading:**
```typescript
// Import only specific icons
import { faUser, faHome, faCog } from '@fortawesome/free-solid-svg-icons';

// Analyse bundle (run after build):
// npx source-map-explorer dist/my-app/*.js

// Angular CLI build with stats:
// ng build --stats-json
// npx webpack-bundle-analyzer dist/my-app/stats.json

// Standalone components are automatically tree-shaken:
@Component({
  standalone: true,
  imports: [
    CurrencyPipe,    // only this pipe, not all CommonModule pipes
    DatePipe,
    RouterLink
  ]
})
export class ProductCardComponent {}
```

---

### Q59. What is Angular Universal (SSR) and when should you use it?

**Answer:**
Angular Universal enables **Server-Side Rendering (SSR)** — the initial HTML is rendered on the server and sent to the browser before JavaScript loads. This improves Time to First Contentful Paint, enables SEO (search engine crawlers see real content), and improves performance on low-powered devices. Angular 17 ships with SSR built in via `@angular/ssr`. Use for public-facing apps that need SEO; skip for authenticated dashboards.

❌ **Wrong — SPA-only for a public e-commerce site (crawlers see empty HTML):**
```html
<!-- What Googlebot sees without SSR -->
<html>
  <body>
    <app-root></app-root>  <!-- empty until JS loads — not indexed! -->
  </body>
</html>
```

✅ **Correct — SSR with Angular 17:**
```bash
# Create new SSR project
ng new my-app --ssr

# Add SSR to existing project
ng add @angular/ssr
```

```typescript
// server.ts — Express server for SSR
import { APP_BASE_HREF } from '@angular/common';
import { CommonEngine }  from '@angular/ssr';
import express from 'express';
import { fileURLToPath } from 'node:url';
import { dirname, join, resolve } from 'node:path';
import bootstrap from './src/main.server';

export function app(): express.Express {
  const server      = express();
  const commonEngine = new CommonEngine();

  server.get('*', (req, res, next) => {
    commonEngine.render({
      bootstrap,
      documentFilePath: join(serverDistFolder, 'index.html'),
      url: req.originalUrl,
      publicPath: browserDistFolder,
      providers: [{ provide: APP_BASE_HREF, useValue: req.baseUrl }],
    }).then(html => res.send(html)).catch(next);
  });

  return server;
}
```

---

### Q60. How does `trackBy` (or `track` in new control flow) improve `@for` performance?

**Answer:**
Without `trackBy`/`track`, Angular destroys and recreates every DOM element whenever the array reference changes — even if only one item was added. With `track`, Angular identifies elements by their unique key and only creates/destroys/moves the elements that actually changed. Critical for large lists or lists that update frequently.

❌ **Wrong — no trackBy on a list that refreshes every 5 seconds:**
```html
<!-- Every refresh destroys and recreates 1000 DOM nodes — janky UX -->
<tr *ngFor="let order of orders">{{ order.id }}</tr>
```

✅ **Correct — track by stable identity:**
```html
<!-- New syntax (Angular 17+) — track is required, compiler enforces it -->
@for (order of orders; track order.id) {
  <tr><td>{{ order.id }}</td><td>{{ order.status }}</td></tr>
}

<!-- Old syntax — trackBy is a method reference -->
<tr *ngFor="let order of orders; trackBy: trackById">{{ order.id }}</tr>
```

```typescript
// Old syntax helper (not needed with new @for)
trackById(_: number, order: Order) { return order.id; }
```

---

*Last updated: 2026 | Angular 17+ / Signals / New Control Flow / SSR*

### Q25. What is the singleton pattern in Angular services? How do you ensure a service is truly a singleton?

**Answer:**
A service is a singleton when only one instance exists per injector. With `providedIn: 'root'`, Angular creates one instance for the root injector. The risk of multiple instances arises when a service is provided in both the root module and a lazy-loaded module, or declared in a shared module's `providers`. Use `forRoot()` pattern or `providedIn: 'root'` to guarantee a singleton.

❌ **Wrong — providing a service in SharedModule.providers causes multiple instances when SharedModule is imported in lazy modules:**
```typescript
@NgModule({
  providers: [UserService] // Every module that imports SharedModule gets its own instance!
})
export class SharedModule {}
```

✅ **Correct — forRoot pattern:**
```typescript
@NgModule({
  // No providers here — don't put services here
})
export class SharedModule {
  static forRoot(): ModuleWithProviders<SharedModule> {
    return {
      ngModule: SharedModule,
      providers: [UserService] // Only registered once when called from AppModule
    };
  }
}

// AppModule:
imports: [SharedModule.forRoot()]

// LazyModule:
imports: [SharedModule] // No forRoot — no duplicate provider

// Better: just use providedIn: 'root'
@Injectable({ providedIn: 'root' })
export class UserService {}
```

---

### Q26. How does DI work in lazy-loaded modules? What are the scoping implications?

**Answer:**
Lazy-loaded modules create their own child injector. Services provided in a lazy module's `providers` array are scoped to that module's injector and its components — they are not shared with eagerly loaded modules. Services with `providedIn: 'root'` remain singletons regardless of lazy loading. This is important for security (user session data shouldn't leak between modules) and memory management.

❌ **Wrong — expecting lazy module service to be accessible in eager module:**
```typescript
@NgModule({
  providers: [CartService] // Only available in LazyShopModule and its children
})
export class LazyShopModule {}

// In AppComponent (eager) — ERROR: CartService not found
constructor(private cart: CartService) {}
```

✅ **Correct — understanding scope:**
```typescript
// Singleton service — available everywhere regardless of lazy loading
@Injectable({ providedIn: 'root' })
export class AuthService {}

// Lazy-scoped service — only in lazy module's component tree
@Injectable()
export class CartService {}

@NgModule({
  providers: [CartService] // Available only within LazyShopModule's injector
})
export class LazyShopModule {}

// If cart needs to talk to auth, inject AuthService (root) within CartService
@Injectable()
export class CartService {
  constructor(private auth: AuthService) {} // AuthService is root — always available
}
```

---

### Q27. What is the inject() function (Angular 14+) and how does it differ from constructor injection?

**Answer:**
The `inject()` function is a functional approach to dependency injection that can be used in the injection context (constructor, field initializer, factory function). It eliminates the need for `@Inject` decorator for `InjectionToken`s and simplifies inheritance. It enables DI in standalone functions and is the preferred API in modern Angular, especially with functional guards and resolvers.

❌ **Wrong — using constructor injection for every dependency in complex hierarchies:**
```typescript
export class BaseComponent {
  constructor(protected router: Router) {}
}
export class ChildComponent extends BaseComponent {
  constructor(router: Router, private service: MyService) {
    super(router); // Must pass all base class deps manually
  }
}
```

✅ **Correct with inject():**
```typescript
import { inject, Component } from '@angular/core';
import { Router } from '@angular/router';

export class BaseComponent {
  protected router = inject(Router); // No constructor needed
}

export class ChildComponent extends BaseComponent {
  private service = inject(MyService); // No super() call needed
  private config = inject(APP_CONFIG); // InjectionToken without @Inject
}

// Functional guard (Angular 15+)
export const authGuard = () => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isLoggedIn() || router.createUrlTree(['/login']);
};
```

---

### Q28. How do you mock services in Angular unit tests?

**Answer:**
Mock services in tests using `TestBed.configureTestingModule` with `providers` using `useValue` (a plain object mock), `useClass` (a mock class), or spy objects created with `jasmine.createSpyObj`. Prefer spy objects for fine-grained control of return values. Avoid actually calling HTTP or external APIs in unit tests.

❌ **Wrong — using real service in unit tests (makes tests slow and fragile):**
```typescript
TestBed.configureTestingModule({
  imports: [HttpClientModule], // Real HTTP — tests make actual requests!
  providers: [UserService]
});
```

✅ **Correct:**
```typescript
describe('UserComponent', () => {
  let mockUserService: jasmine.SpyObj<UserService>;

  beforeEach(() => {
    mockUserService = jasmine.createSpyObj('UserService', ['getUser', 'saveUser']);
    mockUserService.getUser.and.returnValue(of({ id: 1, name: 'Alice' }));

    TestBed.configureTestingModule({
      declarations: [UserComponent],
      providers: [
        { provide: UserService, useValue: mockUserService }
      ]
    });
  });

  it('should load user on init', () => {
    const fixture = TestBed.createComponent(UserComponent);
    fixture.detectChanges();
    expect(mockUserService.getUser).toHaveBeenCalled();
  });
});
```

---

### Q29. What are optional dependencies and how do you use @Optional and @Self / @SkipSelf?

**Answer:**
`@Optional()` marks a dependency as optional — if no provider is found, `null` is injected instead of throwing an error. `@Self()` restricts lookup to the current element's injector only. `@SkipSelf()` skips the current injector and starts lookup from the parent. These decorators give fine-grained control over the DI resolution process and are useful for building extensible components that work with or without certain services.

❌ **Wrong — not using @Optional, causing errors when service is absent:**
```typescript
constructor(private theme: ThemeService) {
  // If ThemeService has no provider, Angular throws NullInjectorError
}
```

✅ **Correct:**
```typescript
import { Optional, Self, SkipSelf, Inject } from '@angular/core';

@Component({ selector: 'app-form-field', template: '' })
export class FormFieldComponent {
  constructor(
    @Optional() private theme: ThemeService, // null if not provided
    @Self() @Optional() private controlContainer: ControlContainer, // only this element's injector
    @SkipSelf() private parentForm: NgForm // skip self, get from parent
  ) {
    if (this.theme) {
      // Use theme
    }
  }
}
```

---

### Q30. What is tree-shakeable DI and why does it matter for bundle size?

**Answer:**
Tree-shakeable DI means a service is only included in the final bundle if something actually injects it. Using `providedIn: 'root'` (or a specific module) makes services tree-shakeable because the provider is defined on the service class itself, not in an NgModule's `providers` array. NgModule `providers` arrays are always included in the bundle regardless of usage, potentially adding dead code.

❌ **Wrong — registering services in NgModule providers (not tree-shakeable):**
```typescript
@NgModule({
  providers: [
    AnalyticsService, // Always bundled, even if never injected
    LegacyService,    // Dead code included in bundle
  ]
})
export class AppModule {}
```

✅ **Correct — tree-shakeable:**
```typescript
@Injectable({
  providedIn: 'root' // Only included if actually injected somewhere
})
export class AnalyticsService {
  track(event: string) { /* ... */ }
}

// Tree-shakeable with InjectionToken
export const FEATURE_FLAGS = new InjectionToken<FeatureFlags>('FeatureFlags', {
  providedIn: 'root',
  factory: () => ({ newUI: false, betaFeatures: false })
});
```


---

# Core Angular Comparisons — Side-by-Side Differences

---

## ANG-C1 — Component vs Directive vs Pipe

| | Component | Directive | Pipe |
|-|-----------|----------|------|
| Has template | ✅ Yes | ❌ No | ❌ No |
| Has selector | Element (`<app-x>`) | Attribute (`[appX]`) / structural (`*appX`) | Used in template `{{ val \| myPipe }}` |
| Purpose | UI building block with view | Add behaviour / modify DOM | Transform display values |
| Types | — | Structural (`*ngIf`, `*ngFor`) / Attribute | Pure / Impure |

```typescript
// Component — has template
@Component({ selector: 'app-card', template: `<div>{{title}}</div>` })
export class CardComponent { @Input() title = ''; }

// Attribute Directive — modifies host element behaviour
@Directive({ selector: '[appHighlight]' })
export class HighlightDirective {
  @HostListener('mouseenter') onEnter() {
    this.el.nativeElement.style.background = 'yellow';
  }
  constructor(private el: ElementRef) {}
}

// Pipe — transforms template value
@Pipe({ name: 'truncate', pure: true })
export class TruncatePipe implements PipeTransform {
  transform(value: string, limit = 50): string {
    return value.length > limit ? value.slice(0, limit) + '...' : value;
  }
}
// Usage: {{ longText | truncate:30 }}
```

---

## ANG-C2 — `ChangeDetectionStrategy.Default` vs `OnPush`

| | Default | OnPush |
|-|---------|--------|
| When CD runs | Every event anywhere in app | Only when `@Input` ref changes, event from template, `async` pipe, or `markForCheck()` |
| Performance | ❌ Checks entire tree | ✅ Skips subtrees with unchanged inputs |
| Mutation detection | ✅ Detects object mutations | ❌ Must use immutable updates |
| Use for | Simple/small components | Performance-critical, large lists |

```typescript
@Component({
  selector: 'app-order-list',
  changeDetection: ChangeDetectionStrategy.OnPush, // only check when inputs change
  template: `<li *ngFor="let o of orders">{{ o.id }}</li>`
})
export class OrderListComponent {
  @Input() orders: Order[] = [];
}

// ❌ Wrong with OnPush — mutating array doesn't trigger CD
this.orders.push(newOrder); // reference unchanged → no update!

// ✅ Correct — new array reference triggers OnPush
this.orders = [...this.orders, newOrder];
```

---

## ANG-C3 — Observable vs Promise

| | Observable | Promise |
|-|-----------|---------|
| Values emitted | Multiple (stream) | Single |
| Lazy / Eager | ✅ Lazy (execute on subscribe) | ❌ Eager (executes immediately) |
| Cancellable | ✅ Unsubscribe | ❌ No |
| Operators | ✅ Rich (`map`, `filter`, `switchMap`, etc.) | Limited (`.then`, `.catch`) |
| Retry / retry logic | ✅ `retry(3)`, `retryWhen()` | Manual |
| Use for | HTTP streams, events, real-time | Single async result (non-Angular code) |

```typescript
// Promise — eager, single value
const p = fetch('/api/orders'); // starts immediately
const data = await p;

// Observable — lazy, can be cancelled
const orders$ = this.http.get('/api/orders'); // NOT started yet
const sub = orders$.subscribe(data => console.log(data)); // starts here
sub.unsubscribe(); // cancel mid-flight ✅
```

---

## ANG-C4 — `ngOnInit` vs Constructor vs `ngAfterViewInit`

| | `constructor` | `ngOnInit` | `ngAfterViewInit` |
|-|--------------|------------|-------------------|
| When called | Class instantiation (DI) | After `@Input` bindings set | After view + child views initialised |
| `@Input` values | ❌ Not yet set | ✅ Available | ✅ Available |
| Child `@ViewChild` | ❌ Not yet set | ❌ Not yet set | ✅ Available |
| Use for | DI injection only | Data fetching, init logic | DOM access, child component interaction |

```typescript
export class OrderDetailComponent implements OnInit, AfterViewInit {
  @Input() orderId!: string;
  @ViewChild('mapRef') mapRef!: ElementRef;

  constructor(private svc: OrderService) {
    // this.orderId is undefined here — don't use inputs in constructor
  }

  ngOnInit() {
    // this.orderId is set — fetch data
    this.svc.getOrder(this.orderId).subscribe(o => this.order = o);
  }

  ngAfterViewInit() {
    // this.mapRef is now available — interact with DOM
    initMap(this.mapRef.nativeElement);
  }
}
```

---

## ANG-C5 — `*ngIf` vs `[hidden]` vs `@if` (Angular 17+)

| | `*ngIf` | `[hidden]` | `@if` (new control flow) |
|-|---------|----------|--------------------------|
| Removes from DOM | ✅ Yes | ❌ No (just hides with CSS) | ✅ Yes |
| Performance | ✅ No DOM for hidden content | ❌ DOM exists, rendering cost | ✅ No DOM |
| Animations | Works with `*ngIf` animation | N/A | Works with `@if` animation |
| `else` block | `*ngIf="x; else tpl"` | Separate element | `@else { }` |
| Syntax | Structural directive | Property binding | Template block |

```html
<!-- *ngIf — removes from DOM -->
<app-chart *ngIf="showChart"></app-chart>

<!-- [hidden] — keeps in DOM, just invisible (use for perf when toggle is frequent) -->
<app-chart [hidden]="!showChart"></app-chart>

<!-- @if — Angular 17+ preferred syntax -->
@if (showChart) {
  <app-chart />
} @else {
  <p>No data</p>
}
```

---

## ANG-C6 — `Subject` vs `BehaviorSubject` vs `ReplaySubject` vs `AsyncSubject`

| | `Subject` | `BehaviorSubject` | `ReplaySubject(n)` | `AsyncSubject` |
|-|----------|------------------|-------------------|----------------|
| Initial value | ❌ None | ✅ Required | ❌ None | ❌ None |
| Late subscriber gets | Nothing | ✅ Latest value | ✅ Last n values | ✅ Last value (on complete) |
| Use for | Event bus | State/current value | Cache last N events | Single async result |
| `.value` property | ❌ | ✅ | ❌ | ❌ |

```typescript
// BehaviorSubject — perfect for shared state
private cartItems$ = new BehaviorSubject<CartItem[]>([]);

// Late subscriber always gets current state
this.cartItems$.subscribe(items => console.log(items)); // gets [] immediately
this.cartItems$.next([item1]); // all subscribers get [item1]
console.log(this.cartItems$.value); // sync access to current value

// ReplaySubject — perfect for event history
const log$ = new ReplaySubject<string>(5); // replay last 5 events
log$.next('event1'); log$.next('event2');
log$.subscribe(e => console.log(e)); // gets event1, event2 immediately
```

---

## ANG-C7 — Service `providedIn: 'root'` vs Module Providers vs Component Providers

| | `providedIn: 'root'` | Module `providers` | Component `providers` |
|-|---------------------|-------------------|----------------------|
| Scope | App-wide singleton | Module scope | Component + children scope |
| Tree-shakeable | ✅ Yes | ❌ No | ✅ Yes |
| Lazy-loaded module | Shared singleton | Module-scoped (separate) | Component-scoped |
| Use for | Global services | Module-specific services | Per-component state |

```typescript
// Singleton — shared across entire app
@Injectable({ providedIn: 'root' })
export class AuthService { }

// Component-scoped — fresh instance per component
@Component({
  providers: [FormValidationService] // new instance for this component tree
})
export class CheckoutComponent { }
// Each CheckoutComponent gets its own FormValidationService instance
```


---

# Extended Angular Comparisons — Side-by-Side Differences

---

## ANG-X1 — Component vs Directive vs Pipe (Extended)

| | Component | Attribute Directive | Structural Directive | Pipe |
|-|-----------|---------------------|---------------------|------|
| Has template | ✅ | ❌ | ❌ | ❌ |
| Selector | Element: `<app-card>` | Attribute: `[highlight]` | Attribute: `*ngIf` | Pipe: `{{ x \| currency }}` |
| Modifies | Creates UI section | Host element appearance/behaviour | DOM structure (add/remove elements) | Transforms values in template |
| Use for | Reusable UI blocks | Behaviour without UI | Conditional/loop rendering | Format data for display |

```ts
// Component — has own template
@Component({ selector: 'app-card', template: '<div>{{title}}</div>' })
export class CardComponent { @Input() title = ''; }

// Attribute Directive — modifies host element
@Directive({ selector: '[highlight]' })
export class HighlightDirective {
  @HostListener('mouseenter') onEnter() {
    this.el.nativeElement.style.backgroundColor = 'yellow';
  }
  constructor(private el: ElementRef) {}
}

// Structural Directive — changes DOM
@Directive({ selector: '[appUnless]' })
export class UnlessDirective {
  @Input() set appUnless(condition: boolean) {
    condition ? this.vcr.clear() : this.vcr.createEmbeddedView(this.tpl);
  }
  constructor(private tpl: TemplateRef<any>, private vcr: ViewContainerRef) {}
}

// Pipe — transforms template values
@Pipe({ name: 'truncate' })
export class TruncatePipe implements PipeTransform {
  transform(value: string, limit = 50): string {
    return value.length > limit ? value.slice(0, limit) + '...' : value;
  }
}
// Usage: {{ longText | truncate:100 }}
```

---

## ANG-X2 — `ChangeDetectionStrategy.Default` vs `OnPush` (Extended)

| | Default | OnPush |
|-|---------|--------|
| When CD runs | Every event anywhere in app | Only when: input ref changes, async pipe emits, `markForCheck()` called, event in component |
| Performance | ❌ Checks entire tree | ✅ Skips subtrees (dramatically faster) |
| Requires | Nothing special | Immutable inputs or Observables |
| Debug difficulty | Easy | Harder (can miss updates with mutable objects) |
| Use for | Simple components | Presentational / "dumb" components, large lists |

```ts
// OnPush — only re-renders when @Input reference changes
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<ul><li *ngFor="let item of items">{{item.name}}</li></ul>`
})
export class ListComponent {
  @Input() items: Item[] = []; // must pass NEW array reference to trigger CD
}

// ❌ This will NOT update OnPush component
this.items.push(newItem);    // mutates existing array — same reference

// ✅ This WILL update OnPush component
this.items = [...this.items, newItem]; // new array reference → CD triggered
```

---

## ANG-C3 — `Observable` vs `Promise` in Angular

| | `Observable` | `Promise` |
|-|-------------|---------|
| Values | Multiple over time | Single |
| Lazy | ✅ Only executes when subscribed | ❌ Executes immediately |
| Cancellable | ✅ `unsubscribe()` | ❌ |
| Operators | Rich (`map`, `filter`, `switchMap`…) | `.then().catch()` only |
| Angular HttpClient | Returns Observable | ❌ |
| Use for | HTTP, events, streams | One-off async operations |

```ts
// Observable — lazy, cancellable, composable
this.http.get<Order[]>('/api/orders')  // does NOT execute yet
  .pipe(
    map(orders => orders.filter(o => o.status === 'pending')),
    catchError(err => of([]))
  )
  .subscribe(orders => this.orders = orders); // executes HERE

// Convert to Promise when needed (e.g. legacy code)
const orders = await this.http.get<Order[]>('/api/orders').toPromise();

// Angular async pipe — auto-subscribes AND auto-unsubscribes
// orders$ | async never leaks memory unlike manual subscribe
```

---

## ANG-C4 — `*ngIf` vs `*ngSwitch` vs `@if` / `@switch` (Angular 17+)

| | `*ngIf` | `*ngSwitch` | `@if` / `@switch` (new syntax) |
|-|---------|-------------|-------------------------------|
| Use for | Boolean show/hide | Multiple conditions on same value | Same as ngIf/ngSwitch but cleaner |
| Else template | `; else ref` | `*ngSwitchDefault` | `} @else {` |
| Performance | Removes from DOM | Removes from DOM | Removes from DOM |
| Available from | Angular 2+ | Angular 2+ | Angular 17+ |

```html
<!-- *ngIf with else -->
<div *ngIf="isLoggedIn; else loginBlock">Welcome!</div>
<ng-template #loginBlock><app-login /></ng-template>

<!-- *ngSwitch -->
<div [ngSwitch]="status">
  <p *ngSwitchCase="'pending'">Waiting...</p>
  <p *ngSwitchCase="'shipped'">On the way!</p>
  <p *ngSwitchDefault>Unknown</p>
</div>

<!-- Angular 17+ control flow — no ngSwitch boilerplate -->
@switch (status) {
  @case ('pending')  { <p>Waiting...</p> }
  @case ('shipped')  { <p>On the way!</p> }
  @default           { <p>Unknown</p> }
}
```

---

## ANG-C5 — `Subject` vs `BehaviorSubject` vs `ReplaySubject` vs `AsyncSubject`

| | `Subject` | `BehaviorSubject` | `ReplaySubject(n)` | `AsyncSubject` |
|-|-----------|------------------|-------------------|---------------|
| Initial value | ❌ None | ✅ Required | ❌ None | ❌ None |
| Late subscriber gets | Nothing past | ✅ Current value | ✅ Last n values | ✅ Last value (on complete) |
| Use for | Events, one-time signals | Shared state (current value needed) | Caching last N, replay | Only care about final value |

```ts
// BehaviorSubject — always has current value, new subscribers get it immediately
const currentUser$ = new BehaviorSubject<User | null>(null);
currentUser$.next(loggedInUser);          // update
currentUser$.getValue();                  // read current synchronously
currentUser$.subscribe(u => /* always gets current value */);

// ReplaySubject — caches last N values for late subscribers
const log$ = new ReplaySubject<string>(5); // cache last 5
log$.next("step 1"); log$.next("step 2");
log$.subscribe(msg => /* gets "step 1", "step 2" immediately */);

// Subject — no memory, late subscribers miss past values
const click$ = new Subject<Event>();
click$.next(event); // subscriber must already be subscribed to receive this
```

---

## ANG-C6 — `@Input()` vs `@Output()` vs Signals (`input()` / `output()`) — Angular 17+

| | `@Input()` / `@Output()` | `input()` / `output()` Signals |
|-|--------------------------|-------------------------------|
| Syntax | Decorator | Function call |
| Reactive | ❌ Need `ngOnChanges` for reactions | ✅ `computed()`, `effect()` |
| Required | `@Input({ required: true })` | `input.required<T>()` |
| Two-way binding | `[(value)]` with EventEmitter | `model()` |
| Change detection | Default / OnPush | ✅ Fine-grained (no zone.js needed) |

```ts
// Classic decorators
@Component({...})
export class CardComponent {
  @Input()  title = '';
  @Output() clicked = new EventEmitter<void>();
}

// Signal-based (Angular 17+ preferred)
@Component({...})
export class CardComponent {
  title   = input.required<string>();     // required signal input
  clicked = output<void>();               // signal output

  // React to input changes automatically
  titleUpper = computed(() => this.title().toUpperCase());
}
```

---

## ANG-C7 — `providedIn: 'root'` vs Module Provider vs Component Provider

| | `providedIn: 'root'` | Module `providers: []` | Component `providers: []` |
|-|---------------------|----------------------|-----------------------------|
| Scope | Application singleton | Module singleton | New instance per component |
| Tree-shakeable | ✅ Yes | ❌ Always bundled | ✅ |
| Use for | Global services (HTTP, Auth, Store) | Feature-module scoped services | Component-specific state |

```ts
// Root singleton — one instance, lazy-loaded, tree-shakeable
@Injectable({ providedIn: 'root' })
export class AuthService { }

// Component provider — fresh instance per component (isolated state)
@Component({
  providers: [FormStateService]  // new instance for THIS component tree
})
export class CheckoutComponent { }
```

---

## ANG-C8 — Template-Driven Forms vs Reactive Forms

| | Template-Driven | Reactive |
|-|----------------|---------|
| Definition | HTML template (`ngModel`) | TypeScript (`FormBuilder`) |
| Validation | HTML attributes | Validator functions |
| Testing | Hard (requires DOM) | ✅ Easy (pure TS) |
| Dynamic fields | ❌ Hard | ✅ `FormArray` |
| Value access | `ngForm.value` | `form.value` |
| Use for | Simple forms | Complex, dynamic, testable forms |

```ts
// Reactive — defined in TypeScript, fully testable
export class OrderFormComponent {
  form = this.fb.group({
    customer: ['', [Validators.required, Validators.minLength(3)]],
    items:    this.fb.array([]),
    total:    [0, Validators.min(0.01)]
  });

  addItem() {
    (this.form.get('items') as FormArray).push(
      this.fb.group({ name: '', qty: 1 })
    );
  }
}

// Template-driven — defined in HTML, less code but less control
// <input [(ngModel)]="order.customer" required minlength="3">
```


---

# 🏢 FAANG Angular & Frontend Architecture Questions

> These questions probe system-level thinking, large-scale architecture decisions, and deep Angular internals — commonly asked at Google, Amazon, and top-tier product companies.

---

## FAANG-NG-1 — How would you architect a micro-frontend system for a large-scale Angular app? (Google/Amazon)

**Answer:**
Micro-frontends extend microservices thinking to the UI layer — each team owns an independently deployable slice of the UI. For large Angular codebases, the two most practical approaches are **Module Federation** and **Single-SPA**.

**Module Federation (Webpack 5):**
Each micro-frontend (MFE) exposes Angular modules as remote entries. The shell app dynamically loads them at runtime without a full redeployment of the host.

```javascript
// webpack.config.js — Remote (Team B's MFE)
new ModuleFederationPlugin({
  name: 'productsMfe',
  filename: 'remoteEntry.js',
  exposes: {
    './ProductsModule': './src/app/products/products.module.ts',
  },
  shared: { '@angular/core': { singleton: true, strictVersion: true } }
});

// webpack.config.js — Shell (Host)
new ModuleFederationPlugin({
  remotes: {
    productsMfe: 'productsMfe@https://products.example.com/remoteEntry.js',
  },
  shared: { '@angular/core': { singleton: true } }
});
```

```typescript
// Shell routing — lazy-load a remote MFE module
const routes: Routes = [
  {
    path: 'products',
    loadChildren: () =>
      loadRemoteModule({ remoteEntry: 'https://products.example.com/remoteEntry.js',
                         remoteName: 'productsMfe',
                         exposedModule: './ProductsModule' })
        .then(m => m.ProductsModule)
  }
];
```

**Shared state between MFEs:**
- **Custom events** (`CustomEvent` / `window.dispatchEvent`) — decoupled, no shared library required
- **Shared state library** — a singleton service published as an npm package (both shell and MFEs depend on it)
- **URL state** — store global state in URL params/hash (survives page refresh, shareable)
- **BroadcastChannel API** — cross-tab, cross-MFE messaging

**Independent deployment checklist:**
- Each MFE has its own CI/CD pipeline
- Semantic versioning on shared contracts
- Feature flags to gate incomplete features at the shell level
- Health check endpoint per MFE

```mermaid
flowchart TD
    SHELL["Shell App\n(Angular host, routing, auth)"]
    SHELL -->|"Module Federation\nremoteEntry.js"| MFE_A["Products MFE\n(Team A — independent deploy)"]
    SHELL -->|"Module Federation\nremoteEntry.js"| MFE_B["Checkout MFE\n(Team B — independent deploy)"]
    SHELL -->|"Module Federation\nremoteEntry.js"| MFE_C["Profile MFE\n(Team C — independent deploy)"]
    SHARED["Shared Library\n(Design System, Auth Service,\nState Contracts)"]
    MFE_A --> SHARED
    MFE_B --> SHARED
    MFE_C --> SHARED
    SHELL --> SHARED

    style SHELL fill:#1565c0,color:#fff
    style MFE_A fill:#2e7d32,color:#fff
    style MFE_B fill:#6a1b9a,color:#fff
    style MFE_C fill:#e65100,color:#fff
    style SHARED fill:#4e342e,color:#fff
```

---

## FAANG-NG-2 — How do you optimize Angular bundle size for a FAANG-scale application?

**Answer:**
Bundle size directly impacts Time-to-Interactive (TTI). At FAANG scale, even a 10KB reduction multiplied across millions of users per day has measurable impact on Core Web Vitals and revenue.

**Audit first — webpack-bundle-analyzer:**
```bash
ng build --stats-json
npx webpack-bundle-analyzer dist/my-app/stats.json
```

**Key optimizations:**

| Technique | Impact | How |
|-----------|--------|-----|
| Lazy-load every feature module | High | `loadChildren` in routes |
| Tree-shake unused library code | High | Mark libraries as `sideEffects: false` in `package.json` |
| Differential loading | Medium | ES2015+ bundle for modern browsers, ES5 fallback |
| `OnPush` + standalone components | Medium | Reduces zone.js overhead |
| Preloading strategy | UX | `PreloadAllModules` vs custom `QuicklinkStrategy` |
| SVG sprite vs inline SVG | Medium | Single HTTP request for icon set |
| `@angular/build` (esbuild) | High | Angular 17+ — 2–4× faster builds, smaller output |

```typescript
// ── Route-level lazy loading (must for every feature) ──
const routes: Routes = [
  { path: '',         loadComponent: () => import('./home/home.component').then(m => m.HomeComponent) },
  { path: 'products', loadChildren: () => import('./products/products.routes').then(m => m.PRODUCTS_ROUTES) },
  { path: 'admin',    loadChildren: () => import('./admin/admin.routes').then(m => m.ADMIN_ROUTES),
    canMatch: [adminGuard] } // admin bundle only loads if user is admin
];

// ── Custom preloading — preload only priority routes ──
@Injectable({ providedIn: 'root' })
export class SelectivePreloadingStrategy implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<unknown>): Observable<unknown> {
    return route.data?.['preload'] === true ? load() : EMPTY;
  }
}
// Usage in route: { path: 'products', data: { preload: true }, loadChildren: ... }
```

```mermaid
flowchart LR
    SOURCE["Source Code"] --> BUILD["Angular Build\n(esbuild / Webpack)"]
    BUILD --> TREESHAKE["Tree Shaking\n(remove dead code)"]
    TREESHAKE --> SPLIT["Code Splitting\n(route lazy chunks)"]
    SPLIT --> COMPRESS["Compression\n(Brotli / gzip)"]
    COMPRESS --> CDN["CDN Edge Cache"]
    CDN -->|"HTML + critical chunk"| USER["User Browser"]
    CDN -->|"Lazy chunks on demand"| USER

    style BUILD fill:#1565c0,color:#fff
    style TREESHAKE fill:#2e7d32,color:#fff
    style SPLIT fill:#6a1b9a,color:#fff
    style CDN fill:#e65100,color:#fff
```

---

## FAANG-NG-3 — How does Angular's Signals reactivity model compare to Zone.js? (Google)

**Answer:**
Zone.js has been Angular's change detection mechanism since v2 — but it comes with significant performance and developer experience costs. Angular Signals (v16+ developer preview, v17+ stable) introduce fine-grained reactivity as a replacement path.

**Zone.js approach:**
Zone.js monkey-patches all async browser APIs (`setTimeout`, `Promise`, `fetch`, `addEventListener`, etc.). When any async operation completes, Angular's `ApplicationRef.tick()` runs change detection on the **entire component tree** (unless `OnPush` is used). This is powerful but imprecise — a single `setTimeout` somewhere triggers checks on every component.

**Signals approach:**
A `signal` is a reactive value holder. `computed()` creates a derived signal. `effect()` runs a side effect when its tracked signals change. Angular's renderer tracks which template reads which signals and only marks that specific component dirty — no zone, no tree traversal.

```typescript
// ─── Zone.js (traditional) ───────────────────────────────────────
@Component({
  selector: 'app-counter',
  template: `Count: {{ count }}`,
  changeDetection: ChangeDetectionStrategy.OnPush // manual optimization needed
})
export class CounterComponent {
  count = 0; // plain property — CD triggered by zone events or markForCheck()

  increment() { this.count++; } // triggers zone → full CD cycle
}

// ─── Signals (Angular 17+) ────────────────────────────────────────
@Component({
  selector: 'app-counter',
  template: `Count: {{ count() }}`, // signals are functions
  // No zone needed — signal graph knows exactly which templates to update
})
export class CounterComponent {
  count = signal(0);                           // writable signal
  doubled = computed(() => this.count() * 2); // auto-derived

  constructor() {
    effect(() => console.log('count changed:', this.count())); // reactive side-effect
  }

  increment() { this.count.update(c => c + 1); } // only THIS component re-renders ✅
}
```

**computed() and effect() rules:**
- `computed()` is lazy and memoized — only re-evaluates when a tracked dependency changes
- `effect()` always runs once on creation, then again whenever any read signal changes
- Both automatically track dependencies at runtime (no dependency array like React's `useEffect`)

**Migration path:**
```typescript
// Gradual migration — Signals and Zone.js coexist
// Step 1: Replace @Input() with input() signal (Angular 17.1+)
@Component({ ... })
export class ProductCard {
  product = input.required<Product>(); // signal-based input
  price = computed(() => this.product().price * 1.1); // derived from input signal
}

// Step 2: Replace @Output() with output() (Angular 17.3+)
addToCart = output<Product>();

// Step 3: provideExperimentalZonelessChangeDetection() — remove zone.js entirely
// bootstrapApplication(AppComponent, { providers: [provideExperimentalZonelessChangeDetection()] })
```

| Aspect | Zone.js | Signals |
|--------|---------|---------|
| CD trigger | Any async operation | Only when tracked signal changes |
| Granularity | Component tree (optimized with OnPush) | Single component / expression |
| Debugging | `NgZone.runOutsideAngular()` needed to escape | No zone — no escape needed |
| Bundle size | ~35KB (zone.js) | ~0KB extra — built into Angular |
| Mental model | Implicit, automatic | Explicit reactive graph |

---

## FAANG-NG-4 — How would you implement server-side rendering for an Angular app at Google scale?

**Answer:**
Angular Universal enables SSR. At FAANG scale, SSR decisions involve CDN caching strategies, hydration approaches, and balancing dynamic vs static rendering per route.

**Angular Universal + TransferState:**
```typescript
// app.config.server.ts
import { provideServerRendering } from '@angular/platform-server';

export const serverConfig: ApplicationConfig = {
  providers: [
    provideServerRendering(),
    provideRouter(routes, withEnabledBlockingInitialNavigation()), // wait for data before rendering
  ]
};

// In a service — avoid double data fetch (server fetches, then client refetches)
@Injectable({ providedIn: 'root' })
export class ProductService {
  private transferState = inject(TransferState);
  private http = inject(HttpClient);
  private PRODUCTS_KEY = makeStateKey<Product[]>('products');

  getProducts(): Observable<Product[]> {
    if (this.transferState.hasKey(this.PRODUCTS_KEY)) {
      const cached = this.transferState.get(this.PRODUCTS_KEY, []);
      this.transferState.remove(this.PRODUCTS_KEY);
      return of(cached); // ✅ hydrate from server-rendered state, no HTTP call
    }
    return this.http.get<Product[]>('/api/products').pipe(
      tap(products => {
        if (isPlatformServer(inject(PLATFORM_ID))) {
          this.transferState.set(this.PRODUCTS_KEY, products); // ✅ embed in HTML
        }
      })
    );
  }
}
```

**Rendering decision per route:**

| Route type | Strategy | Reason |
|-----------|---------|--------|
| Homepage, landing pages | SSG (pre-rendered) | Static, CDN-cacheable, best TTI |
| Product pages (stable data) | ISR / SSG + revalidate | Cache for hours, regenerate on change |
| User dashboard | CSR or SSR (no CDN cache) | User-specific, can't be shared |
| Search results | SSR + short CDN TTL | SEO + freshness |

**CDN caching of SSR responses:**
```typescript
// server.ts (Express) — set cache headers per route
app.get('/products/:id', (req, res) => {
  // Public CDN cache: 1 hour. Browser cache: 5 min.
  res.setHeader('Cache-Control', 'public, max-age=300, s-maxage=3600, stale-while-revalidate=86400');
  // ... render with Angular Universal
});

app.get('/dashboard', (req, res) => {
  res.setHeader('Cache-Control', 'private, no-store'); // user-specific, never cache
});
```

```mermaid
sequenceDiagram
    participant Browser
    participant CDN
    participant NodeServer as Node.js (Angular Universal)
    participant API

    Browser->>CDN: GET /products/123
    alt Cache HIT (within s-maxage)
        CDN-->>Browser: Cached HTML (instant ⚡)
    else Cache MISS
        CDN->>NodeServer: Forward request
        NodeServer->>API: Fetch product data
        API-->>NodeServer: Product JSON
        NodeServer-->>CDN: Rendered HTML + TransferState
        CDN-->>Browser: HTML (with embedded state)
        Note over Browser: Hydration — Angular boots,\nno second API call (TransferState)
    end
```

---

# Frontend Design Patterns

> Every answer in this section follows the same learning path: **question → answer → problem solved → before the pattern → wrong example → correct example → how it works afterward**. The examples use Angular and TypeScript, but the design ideas apply to most component-based frontend frameworks.

## FDP-Q1. Container and Presentational Component Pattern

**Question:** What is the Container/Presentational pattern, what problem does it solve, and how is it used in Angular?

**Answer:** A container component handles data loading, state, routing, and application actions. A presentational component receives data through inputs, renders it, and emits user intentions through outputs. The presentational component does not know where the data came from.

**What problem does this concept solve?** It separates application behavior from UI rendering. This makes visual components reusable, easier to test, and less dependent on HTTP services or global state.

**Before this pattern:** One large component fetched products, filtered them, managed loading, navigated, displayed cards, and updated the cart. A visual change could accidentally affect business logic, and the product card could not be reused with mock or cached data.

❌ **Wrong example — the child component owns everything:**

```typescript
@Component({ selector: 'app-product-list', template: `...` })
export class ProductListComponent {
  private http = inject(HttpClient);
  private router = inject(Router);
  products: Product[] = [];

  ngOnInit() {
    this.http.get<Product[]>('/api/products')
      .subscribe(items => this.products = items);
  }

  buy(product: Product) {
    this.http.post('/api/cart', { productId: product.id }).subscribe();
    this.router.navigate(['/cart']);
  }
}
```

✅ **Correct example — container coordinates, view renders:**

```typescript
@Component({
  selector: 'app-product-page',
  template: `
    <app-product-list
      [products]="products()"
      [loading]="loading()"
      (productSelected)="addToCart($event)" />
  `
})
export class ProductPageComponent {
  private facade = inject(ProductFacade);
  products = this.facade.products;
  loading = this.facade.loading;

  addToCart(product: Product) {
    this.facade.addToCart(product.id);
  }
}

@Component({
  selector: 'app-product-list',
  template: `
    @if (loading()) { <p>Loading...</p> }
    @for (product of products(); track product.id) {
      <button (click)="productSelected.emit(product)">{{ product.name }}</button>
    }
  `,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class ProductListComponent {
  products = input.required<Product[]>();
  loading = input(false);
  productSelected = output<Product>();
}
```

**How it works after this pattern:** The page container decides where products come from and what “add to cart” means. The list only describes the UI contract. Storybook, unit tests, or another page can reuse the list by supplying different inputs.

**When not to use it:** Do not split every two-line component. Use the separation when a component mixes significant orchestration with reusable rendering.

### Practical walkthrough — Container and presentational components: show a booking list

#### Before the pattern

`BookingListComponent` fetches data, parses API errors, stores loading state, checks permissions, opens dialogs, and renders rows. A simple row-design change requires mocking HTTP, router, and authorization. Reusing the list in an admin page triggers a tangle of inputs and flags.

#### After the pattern

The container owns orchestration: it calls the facade, exposes `vm`, and handles navigation. `BookingListViewComponent` accepts `bookings`, `loading`, and `canCancel` as inputs, then emits `cancel` events.

```text
BookingListPage (data + decisions) -> BookingListView (display + events)
```

**What changed:** the view can be tested with plain input data, while the container is tested for decisions. Do not split a three-line component just because the name exists; split when data/orchestration and rendering change for different reasons.

**Build it:** render the view with empty, loading, error, and populated input data without configuring `HttpClient`.

---

## FDP-Q2. Facade Pattern

**Question:** What is the Facade pattern in frontend applications, and why place it between components and application services?

**Answer:** A facade exposes a small, feature-focused API over several lower-level services, stores, and HTTP calls. Components ask the facade for user-facing operations instead of coordinating implementation details themselves.

**What problem does this concept solve?** It reduces component coupling and prevents UI code from knowing how many services, state containers, or API calls are required for one action.

**Before this pattern:** A checkout component called cart, inventory, coupon, payment, analytics, and router services directly. Tests required many mocks, and changing the checkout workflow required editing the component.

❌ **Wrong example — orchestration leaks into the component:**

```typescript
checkout() {
  this.inventory.reserve(this.cart.items()).subscribe(reservation => {
    this.payment.charge(this.card, this.cart.total()).subscribe(receipt => {
      this.analytics.track('purchase', receipt.id);
      this.cart.clear();
      this.router.navigate(['/success', receipt.id]);
    });
  });
}
```

✅ **Correct example — one feature API hides coordination:**

```typescript
@Injectable({ providedIn: 'root' })
export class CheckoutFacade {
  private api = inject(CheckoutApi);
  private router = inject(Router);
  private analytics = inject(AnalyticsService);

  readonly submitting = signal(false);
  readonly error = signal<string | null>(null);

  submit(command: CheckoutCommand) {
    this.submitting.set(true);
    this.api.checkout(command).pipe(finalize(() => this.submitting.set(false)))
      .subscribe({
        next: receipt => {
          this.analytics.track('purchase', receipt.id);
          this.router.navigate(['/success', receipt.id]);
        },
        error: () => this.error.set('Checkout failed. Please try again.')
      });
  }
}

@Component({ template: `<button (click)="submit()">Pay</button>` })
export class CheckoutPageComponent {
  facade = inject(CheckoutFacade);
  submit() { this.facade.submit(this.buildCommand()); }
}
```

**How it works after this pattern:** The component translates clicks into feature actions. The facade owns coordination and exposes UI-ready state. Backend or state-management changes do not force template components to change.

**When not to use it:** A facade that only renames every method of one service adds indirection without simplifying anything.

### Practical walkthrough — Facade: hide several state and API details

#### Before the pattern

Five components inject `HttpClient`, `ActivatedRoute`, a store, and a notification service. Each component knows endpoint URLs and repeats when to refresh bookings. A backend URL change or state-library migration touches every screen.

#### After the pattern

`BookingsFacade` exposes intentions (`load`, `cancel`) and a small view model (`bookings`, `loading`, `error`). Internally it coordinates the API and state store.

```text
Component -> BookingsFacade -> API + Store + Notification
```

**What changed:** UI code talks in product language, and the state/API mechanism is replaceable. A facade must not become a giant “everything service”; keep it around one feature boundary.

**Build it:** replace a direct `HttpClient` call in two components with one facade method and show that only the facade knows `/api/bookings`.

---

## FDP-Q3. Adapter Pattern

**Question:** How does the Adapter pattern protect frontend code from inconsistent API or third-party data formats?

**Answer:** An adapter converts an external data shape into the stable model expected by the application. Only the adapter understands provider-specific field names, null rules, dates, or version differences.

**What problem does this concept solve?** It prevents backend DTOs and third-party schemas from spreading through components. It also provides one place to validate and normalize data.

**Before this pattern:** Every component checked whether a customer was returned as `first_name`, `firstName`, or `display_name`. Date parsing and null handling differed from screen to screen.

❌ **Wrong example — provider details leak into the template:**

```html
<h2>{{ apiUser.display_name || apiUser.first_name + ' ' + apiUser.last_name }}</h2>
<p>{{ apiUser.created_at | date }}</p>
```

✅ **Correct example — adapt at the boundary:**

```typescript
interface UserDto {
  user_id: string;
  display_name?: string | null;
  first_name?: string | null;
  last_name?: string | null;
  created_at: string;
}

interface UserViewModel {
  id: string;
  name: string;
  createdAt: Date;
}

function adaptUser(dto: UserDto): UserViewModel {
  const fallbackName = [dto.first_name, dto.last_name].filter(Boolean).join(' ');
  return {
    id: dto.user_id,
    name: dto.display_name?.trim() || fallbackName || 'Unknown user',
    createdAt: new Date(dto.created_at)
  };
}

getUser(id: string) {
  return this.http.get<UserDto>(`/api/users/${id}`).pipe(map(adaptUser));
}
```

**How it works after this pattern:** Components receive one predictable `UserViewModel`. If the provider releases a new schema, only the boundary adapter and its contract tests change.

**When not to use it:** Do not create duplicate models when the external contract is already stable, internal, and exactly matches what the UI needs.

### Practical walkthrough — Adapter: normalize an unstable API shape

#### Before the pattern

Templates contain `booking.start_time ?? booking.startTime`, compare string statuses, and format currencies with provider-specific fields. When the API changes `guest_name` to a nested `guest.name`, every component breaks.

#### After the pattern

An adapter converts `BookingApiDto` into a stable `Booking` view/domain model at the HTTP boundary.

```text
API DTO -> BookingAdapter -> Booking { guestName, startsAt, isCancelable }
```

**What changed:** the rest of the UI depends on one local language. Put parsing, date conversion, defaults, and compatibility rules in the adapter; do not let a missing API field silently become a dangerous default.

**Build it:** feed two API versions into the adapter and assert both create the same `Booking` model.

---

## FDP-Q4. Repository Pattern for Client Data Access

**Question:** What does the Repository pattern mean in a frontend application?

**Answer:** A frontend repository provides intention-based access to data while hiding whether that data comes from HTTP, IndexedDB, a cache, or a test double.

**What problem does this concept solve?** It keeps transport and persistence details out of feature logic and allows offline, cached, or alternative implementations behind the same contract.

**Before this pattern:** Components built URLs, HTTP parameters, cache keys, and local-storage rules themselves. The same product query behaved differently on different screens.

❌ **Wrong example — storage decisions inside a component:**

```typescript
loadProducts() {
  const cached = localStorage.getItem('products');
  if (cached) this.products = JSON.parse(cached);
  else this.http.get<Product[]>('/api/v2/products?active=true')
    .subscribe(items => localStorage.setItem('products', JSON.stringify(items)));
}
```

✅ **Correct example — depend on an explicit repository contract:**

```typescript
export abstract class ProductRepository {
  abstract findActive(query: ProductQuery): Observable<Product[]>;
  abstract findById(id: string): Observable<Product | null>;
}

@Injectable()
export class HttpProductRepository implements ProductRepository {
  private http = inject(HttpClient);

  findActive(query: ProductQuery) {
    const params = new HttpParams()
      .set('search', query.search)
      .set('page', query.page);
    return this.http.get<ProductDto[]>('/api/products', { params }).pipe(
      map(items => items.map(adaptProduct))
    );
  }

  findById(id: string) {
    return this.http.get<ProductDto>(`/api/products/${id}`).pipe(map(adaptProduct));
  }
}

// Application configuration chooses the implementation.
{ provide: ProductRepository, useClass: HttpProductRepository }
```

**How it works after this pattern:** Feature code asks for active products, not for a particular URL or storage mechanism. Tests provide an in-memory repository, while an offline build can use IndexedDB.

**When not to use it:** For a tiny app with one straightforward endpoint, a typed API service may already be the right abstraction.

### Practical walkthrough — Repository: centralize client data access

#### Before the pattern

Every component builds URLs, query parameters, headers, error mapping, and DTO conversion. One list requests `?from=...`, another forgets pagination, and a cancellation button fails to refresh cached data.

#### After the pattern

`BookingsRepository` owns transport operations such as `search(filters)`, `get(id)`, and `cancel(id)`. It delegates DTO translation to adapters and returns application-friendly models.

**What changed:** HTTP policy has one home, so endpoint changes and contract tests are localized. It does not mean copying server-side repository abstractions; a frontend repository represents a remote data source and caching policy.

**Build it:** add a correlation header once in the repository, then confirm no component constructs HTTP headers itself.

---

## FDP-Q5. Observer and Reactive Data-Flow Pattern

**Question:** How does the Observer pattern work in Angular with RxJS or Signals?

**Answer:** A producer exposes changing state, and interested consumers react when that state changes. RxJS Observables model asynchronous streams; Signals model synchronous reactive state and derived values.

**What problem does this concept solve?** It avoids manual polling and scattered callbacks while keeping derived UI synchronized with its sources.

**Before this pattern:** Components copied shared values into local fields and manually notified one another. Some screens showed old cart counts because one update path forgot to refresh them.

❌ **Wrong example — mutable shared state with manual refresh:**

```typescript
export class CartService {
  items: CartItem[] = [];
}

// Every component must remember to call refreshCount().
this.cart.items.push(item);
this.header.refreshCount();
```

✅ **Correct example — publish readonly reactive state:**

```typescript
@Injectable({ providedIn: 'root' })
export class CartStore {
  private readonly _items = signal<CartItem[]>([]);
  readonly items = this._items.asReadonly();
  readonly count = computed(() => this._items().reduce((n, x) => n + x.quantity, 0));
  readonly total = computed(() => this._items().reduce((n, x) => n + x.price * x.quantity, 0));

  add(item: CartItem) {
    this._items.update(items => [...items, item]);
  }
}

@Component({ template: `<span>Cart ({{ cart.count() }})</span>` })
export class HeaderComponent {
  readonly cart = inject(CartStore);
}
```

**How it works after this pattern:** Components read readonly state. When `add` creates a new item array, Angular recalculates `count` and `total`, and only dependent views update.

**When not to use it:** Do not turn simple one-time values into complex event streams. Also avoid public mutable Subjects or Signals that let any component change state without rules.

### Practical walkthrough — Observer/reactive data flow: keep the screen synchronized

#### Before the pattern

The component calls `load()` in several lifecycle hooks, subscribes without cleanup, and manually sets three booleans. A quick route change can let an old response overwrite the newest search result.

#### After the pattern

Route filters and refresh clicks become streams/signals. `switchMap` cancels obsolete searches, one state source derives loading/data/error, and Angular cleans subscriptions through `async` pipe or `takeUntilDestroyed()`.

```text
filter change -> switchMap(repository.search) -> view model -> template
```

**What changed:** the UI reacts to changing inputs rather than manually coordinating callbacks. Choose the correct operator: `switchMap` for latest search, `concatMap` for ordered saves, `exhaustMap` to ignore double-submit, and `mergeMap` for independent parallel work.

**Build it:** type “a”, “ab”, “abc” quickly and verify only the `abc` response updates the list.

---

## FDP-Q6. State Machine Pattern

**Question:** Why model complex UI workflows as explicit state machines?

**Answer:** A state machine defines the finite states a feature may occupy and the events allowed to move it between states. Impossible combinations become unrepresentable.

**What problem does this concept solve?** It replaces loosely related booleans and ad hoc conditions with explicit, testable workflow rules.

**Before this pattern:** A payment component used `isLoading`, `isSuccess`, `hasError`, and `isCancelled`. Bugs produced states such as loading and successful at the same time.

❌ **Wrong example — contradictory booleans are possible:**

```typescript
isLoading = false;
isSuccess = false;
hasError = false;
isCancelled = false;

submit() {
  this.isLoading = true;
  // One error path forgets to reset isLoading.
}
```

✅ **Correct example — one discriminated state:**

```typescript
type PaymentState =
  | { status: 'idle' }
  | { status: 'submitting' }
  | { status: 'succeeded'; receiptId: string }
  | { status: 'failed'; message: string }
  | { status: 'cancelled' };

state = signal<PaymentState>({ status: 'idle' });

submit(command: PaymentCommand) {
  if (this.state().status === 'submitting') return;
  this.state.set({ status: 'submitting' });
  this.api.pay(command).subscribe({
    next: result => this.state.set({ status: 'succeeded', receiptId: result.id }),
    error: () => this.state.set({ status: 'failed', message: 'Payment failed' })
  });
}
```

**How it works after this pattern:** The template switches on `state().status`, and TypeScript narrows the available fields. Tests verify allowed transitions such as `idle → submitting → succeeded` and rejected transitions such as a second submit while processing.

**When not to use it:** A simple toggle does not need a state machine. Use it for multi-step, asynchronous, or regulated workflows.

### Practical walkthrough — State machine: make booking cancellation states legal

#### Before the pattern

The component has `isLoading`, `isCancelled`, `hasError`, and `isConfirming`. Two booleans can be true together, producing an impossible UI such as “cancelled and showing retry” or allowing double submission.

#### After the pattern

Use named states and allowed transitions:

```text
Idle -> Confirming -> Submitting -> Succeeded
                   \-> Failed -> Confirming
```

Buttons and messages derive from the state. `Submitting` disables a second click; `Succeeded` invalidates/reloads the detail; `Failed` carries a retryable error.

**What changed:** invalid combinations are unrepresentable in the model. A full state-machine library is valuable for complex flows; a discriminated union/signal is often enough for a small component.

**Build it:** write a test that attempts `Succeeded -> Submitting` without a new cancellation command and ensure the transition is rejected.

---

## FDP-Q7. Strategy Pattern

**Question:** How does the Strategy pattern remove large condition chains from frontend business behavior?

**Answer:** Strategy defines a family of interchangeable algorithms behind one interface. Runtime context selects the implementation without changing the caller.

**What problem does this concept solve?** It keeps each variation isolated and makes new behavior additive instead of expanding a central `if/else` block.

**Before this pattern:** Discount calculation used a growing chain for regular, premium, employee, regional, and promotional customers. Every change risked breaking unrelated branches.

❌ **Wrong example — behavior grows in one conditional:**

```typescript
function discount(type: string, total: number) {
  if (type === 'premium') return total * 0.20;
  if (type === 'employee') return total * 0.30;
  if (type === 'seasonal') return total > 1000 ? 150 : 0;
  return 0;
}
```

✅ **Correct example — interchangeable strategies:**

```typescript
interface DiscountStrategy {
  calculate(total: number): number;
}

class PremiumDiscount implements DiscountStrategy {
  calculate(total: number) { return total * 0.20; }
}

class ThresholdDiscount implements DiscountStrategy {
  calculate(total: number) { return total > 1000 ? 150 : 0; }
}

const strategies: Record<CustomerType, DiscountStrategy> = {
  regular: { calculate: () => 0 },
  premium: new PremiumDiscount(),
  seasonal: new ThresholdDiscount()
};

const amount = strategies[customer.type].calculate(cart.total);
```

**How it works after this pattern:** Checkout depends only on `DiscountStrategy`. Each algorithm has focused tests, and a new strategy can be registered without rewriting checkout logic.

**When not to use it:** Two tiny, stable branches may be clearer as a conditional. Apply the pattern when variations change independently or are selected dynamically.

### Practical walkthrough — Strategy: vary validation by country

#### Before the pattern

`AddressComponent` grows a `switch(country)` with postal-code, state, and tax rules. Adding a country edits shared code and makes every path harder to test.

#### After the pattern

Each `AddressValidationStrategy` handles one region. A selector chooses it from a trusted country code; the component calls the stable `validate(address)` method.

**What changed:** rules vary independently and tests are focused. Do not use strategies for two tiny stable conditions—clarity beats ceremony. Keep selection separate from algorithm logic.

**Build it:** add an India strategy and prove that the existing US strategy tests do not change.

---

## FDP-Q8. Factory Pattern

**Question:** When should frontend code use a Factory instead of constructing objects directly?

**Answer:** A factory centralizes creation when selecting or configuring an object requires rules, dependencies, validation, or environment-specific behavior.

**What problem does this concept solve?** It prevents object-creation rules from being duplicated throughout components and keeps callers independent from concrete implementations.

**Before this pattern:** Every page inspected file extensions and manually chose a PDF, image, or video previewer. Some pages forgot unsupported-file handling.

❌ **Wrong example — repeated construction logic:**

```typescript
if (file.type === 'application/pdf') viewer = new PdfViewer(config.pdfWorker);
else if (file.type.startsWith('image/')) viewer = new ImageViewer();
else if (file.type.startsWith('video/')) viewer = new VideoViewer(config.cdn);
else throw new Error('Unsupported');
```

✅ **Correct example — one creation policy:**

```typescript
interface FilePreviewer {
  supports(file: FileInfo): boolean;
  open(file: FileInfo): void;
}

@Injectable({ providedIn: 'root' })
export class PreviewerFactory {
  constructor(@Inject(PREVIEWERS) private previewers: FilePreviewer[]) {}

  create(file: FileInfo): FilePreviewer {
    const previewer = this.previewers.find(x => x.supports(file));
    if (!previewer) throw new Error(`Unsupported file type: ${file.mimeType}`);
    return previewer;
  }
}

this.previewerFactory.create(file).open(file);
```

**How it works after this pattern:** Selection and configuration live in one factory. Adding a spreadsheet previewer means registering a new implementation rather than editing every consumer.

**When not to use it:** Direct construction is clearer when there is only one simple implementation and no creation policy.

### Practical walkthrough — Factory: build a correctly configured form

#### Before the pattern

Two screens manually create booking forms. One omits an async availability validator; another uses a different default guest count. The same business input creates inconsistent forms.

#### After the pattern

`BookingFormFactory.create(existingBooking?)` constructs controls, validators, defaults, and conversion rules in one named place.

```text
Booking data -> FormFactory -> FormGroup with the right rules
```

**What changed:** construction policy is shared and testable. A factory should return a valid object/form, not hide all UI decisions or turn a simple object literal into a ceremony.

**Build it:** test create and edit modes; assert both include the availability validator and that edit mode retains server values.

---

## FDP-Q9. Command Pattern

**Question:** How does the Command pattern support undo, redo, queuing, or audit history in frontend applications?

**Answer:** A command represents a user action as an object with an execution method and, where possible, an inverse operation. The caller invokes commands without knowing their internal steps.

**What problem does this concept solve?** It turns actions into data that can be stored, replayed, queued, audited, or reversed.

**Before this pattern:** A design editor directly modified canvas objects from click handlers. There was no reliable way to undo one change or replay offline edits.

❌ **Wrong example — the click permanently mutates state:**

```typescript
moveRight(shape: Shape) {
  shape.x += 10;
  this.save(shape);
}
```

✅ **Correct example — action and inverse action travel together:**

```typescript
interface Command {
  execute(): Promise<void>;
  undo(): Promise<void>;
}

class MoveShapeCommand implements Command {
  private readonly before: { x: number; y: number };

  constructor(
    private readonly shape: Shape,
    private readonly dx: number,
    private readonly dy: number,
    private readonly documents: DocumentRepository
  ) {
    this.before = { x: shape.x, y: shape.y };
  }

  async execute() {
    this.shape.x = this.before.x + this.dx;
    this.shape.y = this.before.y + this.dy;
    await this.documents.savePosition(this.shape.id, this.shape.x, this.shape.y);
  }

  async undo() {
    this.shape.x = this.before.x;
    this.shape.y = this.before.y;
    // Undo is a new persisted operation, not only a local memory rewind.
    await this.documents.savePosition(this.shape.id, this.shape.x, this.shape.y);
  }
}

class CommandHistory {
  private done: Command[] = [];

  async run(command: Command) {
    await command.execute();
    this.done.push(command); // store only after persistence succeeds
  }

  async undo() {
    const command = this.done.at(-1);
    if (!command) return;
    await command.undo();
    this.done.pop();
  }
}

await history.run(new MoveShapeCommand(shape, 10, 0, documents));
await history.undo();
```

**How it works after this pattern:** Buttons create commands, while a history service executes and stores them only after persistence succeeds. Undo writes a compensating operation, so the server and other clients do not remain at the moved position while only this browser moves back.

**When not to use it:** Ordinary form submission rarely needs command objects. Use it when actions require history, scheduling, retries, or reversal.

### Practical walkthrough — Command: make user actions explicit and reversible when needed

#### Before the pattern

Click handlers directly mutate a local list, call APIs, show toasts, and attempt ad-hoc undo. Keyboard shortcuts and toolbar buttons duplicate the cancellation procedure.

#### After the pattern

Create a `CancelBookingCommand` with `execute()` and, when product semantics allow it, `undo()`/compensation. Buttons, menus, and keyboard shortcuts invoke the same command path.

**What changed:** intent is a first-class object that can be queued, logged, disabled, retried, or undone consistently. UI undo normally means issuing a compensating server command, not rewinding local state while the server remains cancelled.

**Build it:** use one cancel command from a button and `Ctrl+Backspace`, then log its correlation ID for both entry points.

---

## FDP-Q10. Mediator Pattern

**Question:** How does the Mediator pattern reduce direct dependencies between frontend components or feature services?

**Answer:** A mediator coordinates interactions among participants so they communicate through one workflow-focused object rather than referencing one another directly.

**What problem does this concept solve?** It prevents a network of component-to-component dependencies and places cross-feature coordination in one testable location.

**Before this pattern:** Cart, coupon, shipping, and payment components held references to one another or emitted chains of events through several parent levels.

❌ **Wrong example — sibling components control each other:**

```typescript
applyCoupon(code: string) {
  this.cartComponent.recalculate(code);
  this.shippingComponent.refresh(this.cartComponent.total);
  this.paymentComponent.updateAmount(this.cartComponent.total);
}
```

✅ **Correct example — a checkout mediator coordinates the workflow:**

```typescript
@Injectable()
export class CheckoutMediator {
  private cart = inject(CartStore);
  private pricing = inject(PricingService);
  private shipping = inject(ShippingService);

  readonly quote = signal<CheckoutQuote | null>(null);

  applyCoupon(code: string) {
    return this.pricing.quote(this.cart.items(), code).pipe(
      switchMap(price => this.shipping.options(price).pipe(
        map(options => ({ price, options }))
      )),
      tap(quote => this.quote.set(quote))
    );
  }
}
```

**How it works after this pattern:** Components send user intentions to the mediator and render its state. They no longer know which sibling must refresh or in what order.

**When not to use it:** Avoid turning the mediator into a “god service.” Keep it scoped to one workflow and leave domain rules in the appropriate services.

### Practical walkthrough — Mediator: coordinate sibling widgets without parent-child chains

#### Before the pattern

A calendar emits to its parent, which emits to a dashboard, which calls a filter panel, which updates a map. New siblings require more outputs and the tree becomes the accidental integration API.

#### After the pattern

A feature-scoped mediator/event service publishes a typed `BookingSelected` event or shared selected-booking signal. Calendar, map, and details panel communicate through the feature contract.

**What changed:** sibling coordination no longer depends on DOM hierarchy. Scope the mediator to the feature and use explicit event names; a global event bus makes ownership and debugging disappear.

**Build it:** move the map beside—not under—the calendar and confirm selection behavior needs no parent wiring changes.

---

## FDP-Q11. Proxy and HTTP Interceptor Pattern

**Question:** How do Angular HTTP interceptors apply the Proxy or Chain-of-Responsibility pattern?

**Answer:** An interceptor stands between callers and `HttpClient`, adding cross-cutting behavior such as authentication, correlation IDs, timing, or standardized error mapping without changing every request call.

**What problem does this concept solve?** It centralizes behavior that should apply consistently to many requests and prevents duplicated request decoration.

**Before this pattern:** Every API service manually added the token and error handler. One forgotten header caused random authorization failures.

❌ **Wrong example — repeated cross-cutting code:**

```typescript
getOrders() {
  const token = this.auth.getToken();
  return this.http.get('/api/orders', {
    headers: { Authorization: `Bearer ${token}`, 'X-Correlation-ID': crypto.randomUUID() }
  }).pipe(catchError(this.handleError));
}
```

✅ **Correct example — an interceptor decorates matching requests:**

```typescript
export const authInterceptor: HttpInterceptorFn = (request, next) => {
  const auth = inject(AuthService);
  const isOwnApi = request.url.startsWith(environment.apiBaseUrl);
  if (!isOwnApi) return next(request); // never leak token to third-party URLs

  const token = auth.accessToken();
  const secured = request.clone({
    setHeaders: {
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      'X-Correlation-ID': crypto.randomUUID()
    }
  });
  return next(secured);
};
```

**How it works after this pattern:** API services describe endpoints and payloads. The interceptor pipeline consistently adds approved cross-cutting behavior, and each interceptor remains small and ordered.

**When not to use it:** Do not hide business workflows or indiscriminately retry writes in an interceptor. Cross-cutting transport concerns belong here; domain behavior does not.

### Practical walkthrough — Proxy/HTTP interceptor: add cross-cutting HTTP behavior once

#### Before the pattern

Every repository attaches auth tokens, correlation IDs, error logging, and a `401` redirect. A new endpoint forgets one header, while another retries a non-idempotent POST unsafely.

#### After the pattern

Angular interceptors wrap all selected requests. One adds immutable headers, one maps auth failures, one traces; the repository stays about bookings.

```text
Repository -> auth interceptor -> correlation interceptor -> error mapper -> HttpClient
```

**What changed:** transport-wide policy is ordered and reusable. Interceptors cannot replace domain-level authorization or decide product-specific error messages. Document ordering and bypass rules for login/refresh endpoints.

**Build it:** make two repositories and verify both outbound requests contain exactly one correlation ID.

---

## FDP-Q12. Store and Unidirectional Data-Flow Pattern

**Question:** What problem does a feature store and unidirectional data flow solve?

**Answer:** State flows from one controlled store to views, while views send actions back to the store. Updates create new state rather than allowing components to mutate shared objects directly.

**What problem does this concept solve?** It makes state changes predictable, traceable, and testable when several components depend on the same feature data.

**Before this pattern:** Components shared mutable objects and updated them directly. A filtered list, count badge, and detail view could disagree because each maintained its own copy.

❌ **Wrong example — anyone can mutate shared state:**

```typescript
@Injectable({ providedIn: 'root' })
export class BookingState {
  bookings: Booking[] = [];
}

this.state.bookings.push(newBooking);
this.state.bookings[0].status = 'Cancelled';
```

✅ **Correct example — readonly state and named updates:**

```typescript
interface BookingFeatureState {
  bookings: Booking[];
  loading: boolean;
  error: string | null;
}

@Injectable()
export class BookingStore {
  private readonly _state = signal<BookingFeatureState>({
    bookings: [], loading: false, error: null
  });

  readonly state = this._state.asReadonly();
  readonly upcoming = computed(() =>
    this._state().bookings.filter(x => new Date(x.startsAt) > new Date())
  );

  bookingAdded(booking: Booking) {
    this._state.update(s => ({ ...s, bookings: [...s.bookings, booking] }));
  }
}
```

**How it works after this pattern:** Components select readonly state and request named changes. Every update follows one direction, derived values stay synchronized, and mutation logic has focused tests.

**When not to use it:** Do not introduce a global store for local input state or a small isolated component. Keep state as close as practical to where it is used.

### Practical walkthrough — Store/unidirectional flow: avoid competing mutations

#### Before the pattern

List, detail, and calendar components each keep their own mutable booking array. Cancelling from one view leaves another stale; debugging means searching for every mutation.

#### After the pattern

User events dispatch intentions; a reducer/store produces the next state; selectors derive screen-specific views; effects perform remote I/O and dispatch result events.

```text
Intent -> reducer state -> selectors -> view
              ^                |
              +-- effect result+
```

**What changed:** state transitions have a traceable path and all views share a source of truth. Do not introduce a global store for isolated local form state; use component state until sharing/time-travel/debugging value is real.

**Build it:** cancel a booking from detail and verify list and calendar update from one state transition.

---

## FDP-Q13. Decorator Pattern with Directives and Pipes

**Question:** How can Angular directives apply the Decorator pattern to UI behavior?

**Answer:** A directive attaches reusable behavior to an existing element or component without changing its class. It decorates the host with events, attributes, styles, or accessibility behavior.

**What problem does this concept solve?** It prevents the same UI behavior from being copied into many components or encoded in a large base class.

**Before this pattern:** Every button separately implemented permission checks, disabled styling, tooltip text, and click prevention.

❌ **Wrong example — copied permission behavior:**

```html
<button
  [disabled]="!permissions.can('Users.Delete')"
  [title]="permissions.can('Users.Delete') ? '' : 'Not allowed'"
  (click)="permissions.can('Users.Delete') && deleteUser()">
  Delete
</button>
```

✅ **Correct example — decorate any element consistently:**

```typescript
@Directive({ selector: '[appRequiresPermission]' })
export class RequiresPermissionDirective {
  permission = input.required<string>({ alias: 'appRequiresPermission' });
  private auth = inject(PermissionService);
  private host = inject(ElementRef<HTMLButtonElement>);

  constructor() {
    effect(() => {
      const allowed = this.auth.has(this.permission());
      this.host.nativeElement.disabled = !allowed;
      this.host.nativeElement.title = allowed ? '' : 'You do not have permission';
    });
  }
}
```

```html
<button appRequiresPermission="Users.Delete" (click)="deleteUser()">Delete</button>
```

**How it works after this pattern:** Permission presentation is consistent and reusable. The API must still enforce authorization; the directive improves user experience but is not a security boundary.

**When not to use it:** If behavior changes the meaning or structure of an entire feature, a dedicated component is usually clearer than a directive.

### Practical walkthrough — Decorator/directive/pipe: attach one reusable behavior to many elements

#### Before the pattern

Every delete button repeats `permissions.can`, disabled state, tooltip text, and click guards. One forgets the tooltip; another uses a different permission key.

#### After the pattern

`appRequiresPermission` consistently adjusts presentation and interaction. A pipe/decorator can similarly add formatting behavior without changing every host component.

**What changed:** orthogonal UI behavior becomes composable. It is only a usability enhancement: the server must independently authorize delete requests. Prefer a dedicated component when behavior changes the entire feature layout rather than one host concern.

**Build it:** attach the directive to menu item and button; test forbidden state and ensure a manual HTTP request is still rejected server-side.

---

## FDP-Q14. Composite Pattern for Recursive UI

**Question:** How does the Composite pattern simplify trees such as menus, comments, folders, or permission hierarchies?

**Answer:** Composite gives individual items and groups a compatible interface so callers can treat a leaf and a nested collection uniformly.

**What problem does this concept solve?** It removes separate rendering and operation logic for every nesting level and supports arbitrarily deep trees.

**Before this pattern:** The application had separate code for root menu items, child items, and grandchildren. Adding another level required another loop and template.

❌ **Wrong example — hard-coded depth:**

```html
@for (parent of menu; track parent.id) {
  <div>{{ parent.label }}</div>
  @for (child of parent.children; track child.id) {
    <div class="level-2">{{ child.label }}</div>
    <!-- A third level needs another copied block. -->
  }
}
```

✅ **Correct example — one recursive component handles leaves and groups:**

```typescript
interface MenuNode {
  id: string;
  label: string;
  route?: string;
  children?: MenuNode[];
}

@Component({
  selector: 'app-menu-node',
  imports: [RouterLink],
  template: `
    <a [routerLink]="node().route ?? null">{{ node().label }}</a>
    @if (node().children?.length) {
      <ul>
        @for (child of node().children; track child.id) {
          <li><app-menu-node [node]="child" /></li>
        }
      </ul>
    }
  `
})
export class MenuNodeComponent {
  node = input.required<MenuNode>();
}
```

**How it works after this pattern:** The same component renders a leaf or a branch. Filtering, permission checks, and keyboard navigation can operate on the common `MenuNode` structure.

**When not to use it:** A fixed two-level layout with very different designs at each level may be clearer with separate components.

### Practical walkthrough — Composite: render a deep navigation tree

#### Before the pattern

The template has nested loops for parent, child, and grandchild. A fourth level requires copied HTML, accessibility attributes diverge, and a recursive permission filter is impossible to reuse cleanly.

#### After the pattern

One `MenuNodeComponent` receives a `MenuNode` and recursively renders each child. Leaf and branch share the same data contract, while leaf-only behavior uses optional `route` and branch-only behavior uses `children`.

**What changed:** arbitrary depth needs no new template structure. Add cycle protection/server validation—recursive rendering assumes the tree is acyclic—and consider virtual rendering for very large trees.

**Build it:** provide a five-level menu and test that keyboard focus/ARIA levels remain correct at every depth.

---
