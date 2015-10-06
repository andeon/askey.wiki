Askey is a virtual keyboard shortcuts.

This wiki contains information about how translating askey to Non-English. The files to be translating are inside folder "_layouts/dic" at branch gh-pages. 

Follow this structure of nomenclature: Program+languagecode to naming it.

ex:
     
    gimp_es.md

Where program name is GIMP and the language is es (Spanish).

Look this example code in english of gimp_en.md

    ---
    layout: main_gimp
    t:
     en:
      l_tkeyesc: "Close Windows"
      l_tkeyf1: "Help"
    ---

To translate it to portuguese (pt) of gimp_pt.md

    ---
    layout: main_gimp
    t:
     pt:
      l_tkeyesc: "fechar janelas"
      l_tkeyf1: "Ajuda"
    ---
All content inside the quotation marks should be translated, not change the block spaces 

(t:) 0 space

(LC:) 1 spaces

[Shortcut Keys and their Functions:] 2 spaces