# Toast

Toast is a small declarative language for printed circuit boards (PCBs). The source contains all of the board: parts, nets, placement, trace paths, holes, copper zones and slots. A linter then checks part ratings, logic levels and creepage as part of the language.

## Why

- The same source must always give the same board.
- A person or an LLM can write the source. Then a deterministic linter checks it.
- Toast is for small 2-layer boards. It is not a replacement for a GUI on dense or high-speed layouts.

## Status

- Syntax: a draft in [syntax.md](syntax.md). It is in Korean. An English version will follow.
- Parser, linter and compiler: not started.
- First target board: a controller that turns a toaster oven into a reflow oven.

## Please break my language

I want counterexamples:

- rules with more than one possible meaning,
- valid Toast programs that could give a board that you did not want,
- checks that pass when they must fail.

I will turn each counterexample that I can reproduce into a regression test. Please open an issue with the shortest program that shows the problem.

## License

Toast will use the Apache License 2.0 from the first release, 1.0.0. Until then, all rights are reserved.

When you open a pull request, you agree that your contribution is licensed under the Apache License 2.0 from that time.
