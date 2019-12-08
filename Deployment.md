Deployment Dependencies
1. To deploy this properly all the database (v_tab) views should be deployed first.

2. Then the dimensional tables (ptabs) deployed in no particular order of dependency.

3. The fact performance tables should be deployed after.  (Note Market Access been commenting out but please still feel free to review.)

4. (Assisting Scripts) - The three batch files included in the code directory will generated the needed load scripts above by appending the SQL files
into three files - one to deploy the v_tab views, one that will load all the dimensional ptabs, and one that will load the fact performance (ptabs)