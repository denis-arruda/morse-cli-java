# morse-cli-java

A tiny command-line Java script that converts the full command-line argument string into Morse code and prints it to stdout.

What it does

- Joins all command-line arguments into a single input string (preserving spaces).
- Translates letters (A–Z), digits (0–9), spaces (as "/"), and several common punctuation marks into International Morse Code.
- Unknown characters are represented as "?" in the output.

Why Java 25 makes this simpler

This project uses the Java script/shebang mode (invoked with `--source 25`) and top-level declarations so the program runs as a single executable source file without an explicit compilation step. The code also uses concise language features (local `var`, switch expressions with arrow labels and string joining) which reduce boilerplate and make the translation logic compact and readable.

How to run

Make the script executable and run it directly:

chmod +x morse
./morse Hello World

Or run with the Java launcher (requires a JDK that supports --source 25):

java --source 25 morse Hello World

Example output

./morse Hello World

Produces:

.... . .-.. .-.. --- / .-- --- .-. .-.. -..

Notes

- No build or packaging step is required; the single-file script runs directly.
- The mapping covers letters, digits and common punctuation; feel free to extend the map in the source file.
