# React

- Keep render logic shallow. Compute all values before JSX and access props through dot notation.
- Keep business logic, inline computation, nested conditional rendering, and large anonymous functions out of markup.
- Bind named handlers. Extract small components when JSX gets hard to scan.

```tsx
type SubmitButtonPropsT = {
  isFormValid: boolean
  isSubmitting: boolean
  onSubmit: () => void
}

const SubmitButton = (props: SubmitButtonPropsT) => {
  const isSubmitDisabled = !props.isFormValid || props.isSubmitting
  const buttonLabel = props.isSubmitting ? 'Submitting...' : 'Submit'
  const handleSubmit = props.onSubmit

  return (
    <button type="button" disabled={isSubmitDisabled} onClick={handleSubmit}>
      {buttonLabel}
    </button>
  )
}
```
