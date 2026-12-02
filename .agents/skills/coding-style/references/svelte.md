# Svelte 5 coding style

Apply the main coding-style rules and the TypeScript reference when working on TypeScript Svelte components. Use these conventions for new components. Follow the existing reactivity mode when editing legacy components unless the task includes a migration.

## Component structure

- Use `<script lang="ts">` for TypeScript components. Put imports and types first, then props, state, derived values, and handlers.
- Keep each component focused. Extract a component when markup gets hard to scan or a UI section has its own behavior.
- Keep business rules in plain TypeScript so they can run outside the component. Keep component state local until another part of the app needs to own or share it.

## Props and events

- Define a precise props type with a `T` suffix. Use `let props: ComponentPropsT = $props()` and read values through `props.someValue`.
- Treat props as parent-owned. Use typed callback props to request changes. Use `$bindable` only for an intentional two-way component API.
- Bind named arrow handlers directly with attributes such as `onclick={handleSubmit}`. Put event-specific behavior, such as calling `preventDefault()`, inside the handler.

## State and reactivity

- Use `$state` for mutable reactive state that the component owns.
- Use `$derived` for a named value computed from reactive inputs. Use `$derived.by` when the calculation needs several readable steps. Keep derivations free of side effects.
- Use `$effect` for reactive synchronization with external systems, such as a canvas or browser API. Clean up listeners, timers, and subscriptions when the effect reruns or the component is destroyed.
- Put user-triggered side effects in named handlers. Keep values such as labels, filtered lists, and disabled states derived from their inputs.

## Markup

- Compute labels, conditions, lists, and attribute values in the script. Keep markup to named values, simple property reads, and handler references.
- Keep `{#if}` and `{#each}` blocks shallow. For lists whose items can move, be inserted, or be removed, key items by stable IDs.
- Use native controls for interaction. Use a snippet for a short repeated markup fragment and a component when it needs its own state or behavior.

## Example

```svelte
<script lang="ts">
  type SubmitButtonPropsT = {
    isFormValid: boolean
    isSubmitting: boolean
    onSubmit: () => void
  }

  let props: SubmitButtonPropsT = $props()
  let isSubmitDisabled = $derived(!props.isFormValid || props.isSubmitting)
  let buttonLabel = $derived(props.isSubmitting ? 'Submitting...' : 'Submit')

  const handleSubmit = () => props.onSubmit()
</script>

<button type="button" disabled={isSubmitDisabled} onclick={handleSubmit}>
  {buttonLabel}
</button>
```
