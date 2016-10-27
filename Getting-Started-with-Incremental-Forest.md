##### Table of Contents  
[Installation](#install)  
[Examples](#examples)  
[iForest Grammar](#grammar)  

## Building and Installation
<a name="install"/>

[Incremental Forest][iForest] (iForest) requires OCaml 4.03.0 or greater, [OCaml Pads][opads],
and a few OPAM packages.

You can get all the prerequisites by following these steps:

1. [Install OPAM][opamInstall]
2. Run the following commands in your shell:

   > opam update

   > opam switch 4.03.0

   > eval $(opam config env)

   > opam install ocamlfind oasis utop menhir core

3. [Install OCaml Pads][opadsInstall]
4. In the root of this repository, run:

   To build:

   > make && make install

   To rebuild:

   > make && make reinstall

   If you get errors, try

   > ocamlfind remove forest

Our build scripts are generated using [Oasis](http://oasis.forge.ocamlcore.org) and use [OPAM](https://opam.ocaml.org) to manage OCaml packages.

## Examples
<a name="examples"/>

We have developed a number of examples that illustrate the main features of the language. Each example is contained in a separate subfolder of the `examples` directory.

To compile, desugar, or run example [x], execute the following commands in the `examples` directory:
- Compile: 

> `make [x]`

- Desugar: 

> `./desugar.sh [x]/[x].ml`

- Run:

> `./[x].native`

E.g. if [x] is [simple], it would be:

> `make simple`

> `./desugar.sh simple/simple.ml`

> `./simple.native`

Following are descriptions of several iForest examples.

#### 1. Simple

This example attempts to load the contents of the files `bar` and `ack`. Sample data for these files is provided in the `examples/simple/exDir directory`. The `bar` file is optional but the `ack` file must be present. Loading of the `ack` file is delayed. The OCaml application code forces loading of `ack` (using `foo_cur`) and prints its contents.

```
[%%forest {| 

  ofile = file option

  d = directory { foo is "ack" :: <file> ;
                  baz is "bar" :: ofile
                }
|}]
```

A good exercise is to modify the example to make it progressively more complicated. For example, try modifying `ack` by passing in the md from the `load foo_cur` operation and a different string to the function `manifest foo_cur` (which takes a `rep` and `md` pair) to obtain a `manifest` then store it using the `store` function.

#### 2. Universal

The universal iForest description matches any filestore. Using iForest skins, we can write a simple application that loads the file system up to a certain depth:

To run this application, execute:
> `./universal.native directory [mode] [depth]`

This command will load all files, symbolic links, and sub-directories in `directory` to a depth of `depth`, printing the contents of all ASCII files and directories it encounters. The `mode` argument is a string that is either `"classic"` or `"inc"` and determines whether to perform the load incrementally or all at once. Note that on many directories, the non-incremental version will either take forever or crash after running out of memory. 

Try running it on `examples/universal/tstdir`. To see how iForest handles errors, create a file for which you do not have read permission (e.g., `touch foo && chmod 000 foo`), and then run the application again. 

The definition of the universal description in iForest is as follows:

```
[%%skin {|
  uniSkin = dir([<>])
}|]

[%%forest {|
  universal = directory { asc is [ f :: file | f <- matches GL "*", $get_kind f_att = AsciiK$];
                          bin is [ b :: file | b <- matches GL "*", $get_kind b_att = BinaryK$];
                          sym is [ l :: link | l <- matches GL "*", $get_kind l_att = SymK$];
                          dir is [ d :: universal | d <- matches GL "*", $get_kind d_att = DirectoryK$]
                        }

  universal_inc = universal @ uniSkin
|}]
```

This introduces a basic skin that delays loading below each directory (see our [paper][iForest] for details on syntax). The main `universal` description is recursive and has cases for ASCII files (`asc`), binary files (`bin`), symbolic links (`sym`), and sub-directories (`dir`). We use comprehensions with a generator (`f <- matches GL "*"`) and predicates (`$get_kind f_att = AsciiK$`) to filter the contents of the current directory. Here the variable `f_att` is bound to the file system attributes for the file `f` matched by the comprehension. These attributes are part of the standard iForest metadata.

As with the simple example, there are many simple exercises that can be done by modifying this description or the OCaml application that uses it. We have included some code for adding (and subsequently removing, to go back to the initial state) a line to each ASCII file. This code also provides another look at iForest's storing functionality. 

#### 3. PaperEx

This is the running-example described in Section 2 of the [paper][iForest]. It loads a directory containing an `index` file and a `data` directory that contains exactly the files specified in the index. 

```
[%%forest {|
  d = directory { 
        index is "index.txt" :: file ;
        data is [ f :: <file> | f <- $lines index_rep$ ] 
      }
|}]
```

As in the paper, we include both incremental and non-incremental versions. If you desugar the iForest version (`./desugar.sh paperEx/paperEx.ml`), you should see the generated code from the paper, as well as other generated code.

#### 4. Accounts

This example models a simple bank account. A bank is a directory containing data for each of its clients. A client is a directory containing `checking` and `savings` accounts. Each account is a directory containing any number of account files whose name matches "*.acc". Each account is a file containing a single integer. This example is notable because it is the first one that uses PADS, albeit, simplistically to load a single integer. 

```
[%%pads {|
  ptype acc = Pint
|}]

[%%forest {|
  accounts = map [ acc :: pads acc | acc <- matches GL "*.acc" ]

  client = directory {
    checking is "checking" :: accounts;
    savings is "savings" :: accounts
  }

  bank = map [ clis :: <client> | clis <- matches GL "*" ]
|}]
```

The OCaml application provides functions for checking the balance of a client (`balance`), withdrawing money from an account type (`withdraw_from_accounts`), that is checking or savings, withdrawing money from a client (`withdraw`), and transferring money between two clients (`transfer`). The latter uses `withdraw` twice in the expected way. `withdraw` first attempts to withdraw funds from checking accounts and then savings accounts until the desired amount has been withdrawn. The compiled binary takes three arguments: The client to transfer money from, the client to transfer money to, and the amount to transfer. 

### SWAT

The final example models the filestore used to store data in the [Soil and Water Assessment Tool](http://swat.tamu.edu) (SWAT). This example is given in the 'swat' directory.

The main `swat.ml` file contains all of the iForest descriptions needed to load a SWAT data directory. The details are likely not comprehensible without an understanding of the SWAT file formats but to summarize: there are about 400 lines of PADS descriptions and 100 lines of iForest and Skin definitions. The `swatLandUse.ml` file contains the code for the Land Use experiment from our paper. The `swatCalibration.ml` file contains the code to run the Calibration experiment from the paper.

## iForest BNF Grammar
<a name="grammar"/>

The iForest abstract syntax can be summarized as follows:

<TABLE CELLSPACING=6 CELLPADDING=0>
<TR><TD ALIGN=right NOWRAP><I>forest_decl</I></TD><TD ALIGN=center NOWRAP>&#XA0;::=&#XA0;</TD>
<TD ALIGN=left NOWRAP>identifier <B>=</B> <I>forest_ast</I>
</TD></TR>

<TR><TD ALIGN=right NOWRAP><I>forest_ast</I></TD><TD ALIGN=center NOWRAP>&#XA0;::=&#XA0;</TD>
<TD ALIGN=left NOWRAP>
<B>file</B>   &#X2223; 
<B>link</B>   &#X2223; 
<B>URL</B> <I>forest_ast</I>  &#X2223; 
identifier  &#X2223; 
<I>forest_ast</I> <B>option</B>   &#X2223;
<I>path_type</I> <B>::</B> <I>forest_ast</I>  
</TD></TR>

<TR><TD ALIGN=right NOWRAP></TD><TD ALIGN=center NOWRAP> &#X2223;</TD>
<TD ALIGN=left NOWRAP> 
[ <B>map</B> ] <B>[</B> <I>forest_ast</I> <B> | </B> <I>g_or_ps</I> <B>]</B>   &#X2223;
<B>directory</B>  <B>{</B> <I>direntries</I> <B>}</B> &#X2223;
<I>forest_ast</I> <B>where</B>   <I>ocamlexp</I>
</TD></TR>

<TR><TD ALIGN=right NOWRAP></TD><TD ALIGN=center NOWRAP> &#X2223;</TD>
<TD ALIGN=left NOWRAP> 
<B> pads </B> identifier  &#X2223;
&lt; <I>forest_ast</I> &gt; 
</TD></TR>

<TR><TD ALIGN=right NOWRAP><I>path_type</I></TD><TD ALIGN=center NOWRAP>&#XA0;::=&#XA0;</TD>
<TD ALIGN=left NOWRAP>
str_lit  &#X2223; 
identifier  &#X2223; 
<I>ocamlexp</I>
</TD></TR>

<TR><TD ALIGN=right NOWRAP><I>ocamlexp</I></TD><TD ALIGN=center NOWRAP>&#XA0;::=&#XA0;</TD>
<TD ALIGN=left NOWRAP>
<B>$</B> OCAML_CODE <B>$</B>
</TD></TR>

<TR><TD ALIGN=right NOWRAP><I>g_or_p</I></TD><TD ALIGN=center NOWRAP>&#XA0;::=&#XA0;</TD>
<TD ALIGN=left NOWRAP>
identifier <B>&lt;-</B> <I>generator</I> &#X2223; 
<I>ocamlexp</I>
</TD></TR>

<TR><TD ALIGN=right NOWRAP><I>g_or_ps</I></TD><TD ALIGN=center NOWRAP>&#XA0;::=&#XA0;</TD>
<TD ALIGN=left NOWRAP>
<I>g_or_p</I>  &#X2223;
<I>g_or_p</I><B>,</B> <I>g_or_ps</I>
</TD></TR>

<TR><TD ALIGN=right NOWRAP><I>generator</I></TD><TD ALIGN=center NOWRAP>&#XA0;::=&#XA0;</TD>
<TD ALIGN=left NOWRAP>
<B>matches</B> <I>re_type</I> str_lit  &#X2223;
<I>ocamlexp</I>
</TD></TR>

<TR><TD ALIGN=right NOWRAP><I>re_type</I></TD><TD ALIGN=center NOWRAP>&#XA0;::=&#XA0;</TD>
<TD ALIGN=left NOWRAP>
<B>RE</B> &#X2223; <B>GL</B>
</TD></TR>

<TR><TD ALIGN=right NOWRAP><I>direntry</I></TD><TD ALIGN=center NOWRAP>&#XA0;::=&#XA0;</TD>
<TD ALIGN=left NOWRAP>
identifier <B>is</B> <I>forest_ast</I>
</TD></TR>

<TR><TD ALIGN=right NOWRAP><I>direntries</I></TD><TD ALIGN=center NOWRAP>&#XA0;::=&#XA0;</TD>
<TD ALIGN=left NOWRAP>
<I>direntry</I>  &#X2223;
<I>direntry</I><B>;</B> <I>direntries</I>
</TD></TR>
</TABLE>

where str_lit is a string literal and OCAML_CODE is an OCaml expression.
In <I>path_type</I>, the OCaml expression must be of type `string` whereas in <I>g_or_p</I> or the predicate case of <I>forest_ast</I>, it must be of type `boolean`.


[opads]: https://github.com/padsproj/opads "OCaml Pads Repository"
[opadsInstall]: https://github.com/padsproj/opads#install "Installing OCaml Pads"
[iForest]:
http://www.cs.cornell.edu/~dilorenzo/docs/incremental-forest.pdf
"Incremental Forest Paper"
[opamInstall]: https://opam.ocaml.org/doc/Install.html
"How to install OPAM"