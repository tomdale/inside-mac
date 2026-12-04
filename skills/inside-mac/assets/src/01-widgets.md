# Widgets

A widget renders one value and releases its canvas on disposal.

**Read this chapter if:**

- Your application creates and draws widgets on a canvas.
- A disposed widget throws on a later render call.

**In this chapter you will:**

- Follow a widget from creation through rendering and disposal.
- Handle errors when a caller renders a disposed widget.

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
