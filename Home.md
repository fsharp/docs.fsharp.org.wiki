# docs.fsharp.org plan-of-attack

[Proposal](https://github.com/fsharp/fsharp.org/issues/995)

 - [ ] Setup FSDocs Github action, based on fsharp-core-docs Should publish `output` folder.
 - [ ] Include F# Library Reference -- Generated API docs. currently [here](https://github.com/fsharp/fsharp-core-docs)
 - [ ] Include (convert?) Spec non-markdown content  -- currently [here](https://fsharp.github.io/fsharp-core-docs)
 - [ ] Include F# Language Spec markdown docs -- currently [here](https://github.com/fsharp/fslang-spec)
 - [ ] Include F# Compiler Docs -- This also generates API docs. currently [here](https://fsharp.github.io/fsharp-compiler-docs/)
 - [ ] Modify [old site](https://fsharp.github.io/fsharp-core-docs/)(s) to 301 redirect page requests to the new docs.fsharp.org
 - [ ] Design site navigation to include new content
 - [ ] Implement search -- I think FSDocs will only index the generated API docs (i.e. the Library Reference). Another option could be to get an [Algoria open source / non-profit license](https://www.algolia.com/for-open-source).
 - [ ] There are a few links to the current site on learn.microsoft.com. Submit a PR to update these.
 - [ ] Improve styling / CSS. Perhaps HTMX boost the site as I did with fsharp.org?

