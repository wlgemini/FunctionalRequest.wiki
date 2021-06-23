Todo:
1. using `@propertyWrapper` to access `Requestable`'s underlaying state
2. using `@resultBuilder` to create `Config`

Design:
1. using `@resultBuilder` define `DefaultConfig` as a static value, `DefaultConfig` is global
2. using `@resultBuilder` define `ModuleConfig` as a static value, `ModuleConfig` inherent state from `DefaultConfig`
3. define `API`, inherent state from `ModuleConfig` , using modifier to change those state
4. using `@propertyWrapper` define `@Task`, which can access underlaying state of `API`, also can cancel task.