On the production server:

    pg_dump forestplanner > /tmp/forestplanner_20130903.dump 
    bzip2 /tmp/forestplanner_20130903.dump

Now transfer it to stage or dev and restore it.

    bunzip2 forestplanner_20130903.dump.bz
    dropdb forestplanner
    createdb -T template0 forestplanner
    psql forestplanner < forestplanner_20130903.dump

If you get errors related to ROLE/user not existing, make sure you create that postgres user in the new environment:

    createuser ubuntu