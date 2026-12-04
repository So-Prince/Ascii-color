# ASCII Color

A Go command-line exercise that extends ASCII-art text rendering with colour selection.

## Intended usage
The exercise specification describes a colour option in this form:

    go run main.go --color=red kit "a king kitten have kit"

The colour flag selects the colour, while the optional substring identifies which matching text should be highlighted. The specification also describes colouring the complete string when no substring is supplied.

## Requirements
- Go installed.
- The banner/font data file expected by the program must be available at the path used in the source. The current repository root listing should be checked for this asset before running.

## Run
From the repository root:

    go run main.go

Add the CLI arguments required by the implementation after the file name.

## Concepts practised
- Command-line argument parsing
- String matching
- ANSI terminal colour output
- Input validation
- Text rendering

## Quality checks
    go test ./...
    go vet ./...

## Author
Prince Ofuru Solomon — [GitHub](https://github.com/So-Prince)

*The usage description reflects the exercise requirements; consult the implementation for the exact current behaviour. The referenced banner asset may need to be added before the program runs successfully.*