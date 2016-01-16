# Client Data

Aside from building the serverside data, you also need to clone our version of the client data with appearances.

[Serverside Appearance Files](http://stellabellum.net/staff/clientdata)

You should 

    cd /path/to/swg/data/sku.0/sys.client/compiled

Then clone this repo. You should also remove any other sku.[1-3] or sku.ja folders you may have inside data, as those are also client only. You'll then need to edit your exe/shared/servercommon.cfg to remove those old, dead paths.
