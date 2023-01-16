# Getting Started

The Governance Rules Playground is a straightforward tool. You can use it to validate a JSON/YAML document against a Spectral Ruleset and any custom functions you may have written.

The tool will then show you a list of any JSONPath matches found in the document (based on the `given` statements in your rules), as well as any Spectral rule validation failures.

## Sample Ruleset

You can get started using the sample ruleset provided when you first load the page:

```yaml
rules:
  paths-kebab-case:
    description: Paths should be kebab-case.
    message: "{{error}}"
    severity: warn
    given: $.paths[*]~
    then:
      function: pattern
      functionOptions:
        match: "^(\/|[a-z0-9-.]+|{[a-zA-Z0-9_]+})+$"
```

This rule is validating that the Paths within an OpenAPI specification document match a particular format - kebab case.  

This rule is extracting the paths from the document using the JSONPath statement `$.paths[*]~` and it is comparing each path against a regular expression `^(\/|[a-z0-9-.]+|{[a-zA-Z0-9_]+})+$`.

The results of this regular expression match are returned as part of the process. Any violations will result in a Spectral error, and the line number in the document will be returned allowing you to fix the issue.

## Built In Functions

Spectral supports several [core functions](https://meta.stoplight.io/docs/spectral/cb95cf0d26b83-core-functions) to perform your validations e.g.

- truthy / falsy - ensures a provided field exists or does not exist
- pattern - matches/not-matches a field against a regexp
- alphabetical - ensures a given list is in alphabetical order
- schema - ensures a given object matches a specified JSONSchema representation.

Check the documentation to find a function that meets your needs.

## Custom Functions

In the event that one of the spectral core functions doesn't meet your need, you are able to introduce spectral [custom functions](https://meta.stoplight.io/docs/spectral/a781e290eb9f9-custom-functions) to perform your validations. 

The Governance Rules Playground supports any number of custom functions to be used as part of your validations. 

To support multiple functions, each must start with an initial comment with the name of the function e.g.

```js
//function: hello <-- This is critical, do not forget this.
export default input => {
  if (input !== "hello") {
    return [
      {
        message: 'Value must equal "hello".',
      },
    ];
  }
};
```

This same name must then be used at the top of your spectral ruleset, and within your `then` validation block e.g.

```yaml
functions: [hello]
rules:
  paths-hello:
    description: Paths should return the word 'hello'
    message: "{{error}}"
    severity: warn
    given: $.paths[*]~
    then:
      - function: hello
```

As each function must provide an `export default` statement, the UI will advise there is an issue, however the service splits the custom functions based on the initial comment names so these end up being evaluated as separate functions.

This is an example of a custom function with multiple functions:

```js
//function: hello
export default input => {
  if (input !== "hello") {
    return [
      {
        message: 'Value must equal "hello".',
      },
    ];
  }
};

//function: world
export default input => {
  if (input !== "world") {
    return [
      {
        message: 'Value must equal "world".',
      },
    ];
  }
};
```

The accompanying spectral rule would need to declare both functions in order for these to be used e.g.

```yaml
functions: [hello, world]
rules:
  paths-hello:
    description: Paths should return the word 'hello'
    message: "{{error}}"
    severity: warn
    given: $.paths[*]~
    then:
      - function: hello
      - function: world
```

You can build more complicated functions that use the `functionOptions` keyword as part of the `then` expression.  

```yaml
functions: [hello]
rules:
  paths-hello:
    description: Paths should return the word 'hello'
    message: "{{error}}"
    severity: warn
    given: $.paths[*]~
    then:
      - function: hello
        functionOptions:
          - value: "world"
```

These are exposed in your function through the `options` argument provided to your custom function:

```js
//function: hello
export default (input, options) => {
  if (input !== options.value) {
    return [
      {
        message: `Value must equal '${options.value}'`
      },
    ];
  }
};
```

For further support take a look at the spectral documentation or raise an issue on this repo.