# Widgets

A widget renders one value and releases its canvas on disposal.

**Read this chapter if:**

- your application creates and draws widgets on a canvas;
- a disposed widget throws on a later render call.

**In this chapter you will:**

- follow a widget from creation through rendering and disposal;
- handle errors when a caller renders a disposed widget.

## The Widget Lifecycle

**Figure 1-1: A widget draws nothing until its first render() call.**

```mermaid
stateDiagram-v2
  [*] --> idle
  idle --> rendered: render()
  rendered --> disposed: dispose()
  disposed --> [*]
```

| State | Meaning |
|---|---|
| `idle` | Created, not yet drawn |
| `rendered` | Drawn at least once |
| `disposed` | Canvas released |

```ts
const widget = createWidget({ value: 42 });
await widget.render();
```

> [!WARNING]
> Do not call `render()` after `dispose()`. The widget has released its canvas, so the call throws.
