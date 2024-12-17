This is a compilation of resources on **literate programming** available on the internet. 

## Talks by Donald Knuth

* Course where Donald Knuth discusses literate programming by reviewing students reports (1987):
  * [youtube (part 1)](https://www.youtube.com/watch?v=U8LttJ1rvWI) 
  * [youtube (part 2)](https://www.youtube.com/watch?v=ObxmXC2NCMA)


## Paper on WEB

* Original paper which describes WEB (1984): [literateprogramming.com](http://literateprogramming.com/knuthweb.pdf)
* Great review of the paper by Vivek Haldar (2021): [youtube](https://www.youtube.com/watch?v=lSVQ5KQ_jM4&feature=emb_title)

## Posts on literate programming

* What even is "literate programming"? by Alex Nelson (2024): [github.io](https://pqnelson.github.io/2024/05/29/literate-programming.html)

## literateprograms.org

A wiki where every program is written in the literate programming style : [literateprograms.org](https://literateprograms.org/)

## Modern Tools for literate programming

| Name |  Weave | Tangle | Recursive Tangle | Bi-directional | Examples |
|------|--------|--------|------------------|---------|---------|
| [srcweave](https://github.com/justinmeiners/srcweave) | ✅ | ✅ | ✅ | | [1](https://github.com/justinmeiners/srcweave/blob/master/tests/hello/hello.lit) [2](https://www.jmeiners.com/lc3-vm/) |
| jupyter |  ✅ | ✅ |  | | |
| [ntangle.nvim](https://github.com/jbyuki/ntangle.nvim) | | ✅ | ✅ | | [1](https://github.com/jbyuki/ntangle.nvim/blob/master/src/core/tangle.lua.t) |
| [Literate](https://github.com/zyedidia/Literate) |  ✅ | ✅ | ✅ | | [1](https://zyedidia.github.io/literate/literate-source/) |
| [neorg](https://github.com/nvim-neorg/neorg) ||✅ ||| [1](https://github.com/nvim-neorg/neorg/wiki/Tangling) |
| [entangled](https://github.com/entangled/entangled.py) |✅|✅ |✅|✅| [1](https://raw.githubusercontent.com/entangled/entangled.py/refs/heads/main/test/data/hello-world/hello-world.md) | 