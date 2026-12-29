# Redux

Redux is a predictable state container based on a single store, dispatched actions, and reducers that calculate the next state. Modern Redux applications should generally use Redux Toolkit rather than hand-writing store setup and immutable update logic.

Typical flow: a component dispatches an action; a reducer updates state; subscribed UI selects the data it needs. Keep state serializable when possible, and put side effects in an established middleware or data-fetching layer rather than reducers.

**Exercise:** Draw the data flow for adding an item to a list. Identify which data belongs in component state and which, if any, belongs in shared application state.