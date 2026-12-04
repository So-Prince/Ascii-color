# ASCII Color

A Go command-line exercise that extends ASCII-art text rendering with colour selection.

## Intended usage
The exercise specification describes a colour option in this form:
    go run . --color=red kit "a king kitten have kit"

The colour flag selects the colour, while the optional substring identifies which matching text should be highlighted. The specification also describes colouring the complete string when no substring is supplied.

## Requirements
- Go installed.

    go version

## Run
From the repository root:
    go run .

Use the source implementation to confirm the currently supported argument format and banner behaviour.

## Concepts practised
- Command-line argument parsing
- String matching
- ANSI terminal colour output
- Input validation
- Reusing text-rendering logic

## Quality checks
    go test ./...
    go vet ./...

## Author
Prince Ofuru Solomon — https://github.com/So-Prince

*The usage description reflects the exercise requirements; consult the implementation for the exact current behaviour.*