# Client Data

Aside from building the serverside data, you also need to clone our version of the client data with appearances.
You should 

    cd /path/to/swg/data/sku.0/sys.client/compiled
    git clone git@git.stellabellum.net:staff/clientdata.git

You should also remove any other sku.[1-3] or sku.ja folders you may have inside data, as those are also client only. You'll then need to edit your exe/shared/servercommon.cfg to remove those old, dead paths.

## Appearances Causing Interaction Issues

If an intractable item isn't visible or working in the game, you need to remove the appearance line from it's tpf, and rebuild.
