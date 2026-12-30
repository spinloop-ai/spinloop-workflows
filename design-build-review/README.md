# Design, build, review

A three-step workflow based on the factory's design/build/review example.
The design step writes `DESIGN.md`, implementation follows it with tests, and
review writes `REVIEW.md` after checking the result against the design. Steps
use `prompt` for agent work or multiline `run` for deterministic shell work;
shell steps receive no credentials or factory environment.
