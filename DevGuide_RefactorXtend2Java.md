Some steps to consider when refactoring compiled Xtend code to Java again (see #1569):

1. Disable Automatic Build
1. Move Java sources from `xtend-gen` to `src`
1. Auto-Format the source code
1. Perform _Source / Clean Up_ action. See [here](https://github.com/eclipse/xtext-core/pull/1268#issuecomment-547973467) for the cleanup actions settings to apply.
1. Remove `@SuppressWarnings("all")`
1. Start manual source cleanup
1. Move constructor to appropriate place. Often they are much too late in the code
1. Remove `super()` calls in constructors
1. Look for unnecessary `final` modifiers, esp. in parameters
1. Remove references to active annotations. The resulting code should not import anything unnecessary from `org.eclipse.xtext.xbase.lib`.
1. `hashCode`: Use `java.util.Objects#hash()`
1. Replace Guava `Objects#equal()` by Java `Objects#equals()`
1. Look out for double parantheses `((`. Sometimes expressions are unnnecessarily enclosed by parentheses.
1. Remove unnecessary `this.` qualifiers
1. Update copyright header upper year
1. Remove unused imports
1. Use method references where appropriate
1. When nested classes are used, access to them e.g. in casts are unnecessarily qualified by the enclosing type name.
1. Resolve usage of `Exceptions#sneakyThrow()`
