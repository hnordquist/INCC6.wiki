IAEA has 10 ‘pull requests’, containing potentially useful fixes and improvements, for INCC6. 

IAEA provides these as 10 sequential pull requests for the ‘master’ branch or trunk. Each pull request is on a commit made into a uniquely named branch. Every pull request branch is based on the ‘master’ branch, with the preceding pull request commits included. The pull requests are not all mutually exclusive, especially the database schema changes. Consider managing each request in the order presented here. 

Commits with database schema changes are marked with **DB**

Commits with significant bug fixes are marked **X**

The branch ‘IAEAContrib’ has all 10 commits mentioned above, as does PR10IAEA. These branches contain new features and bug fixes from IAEA for LANL.

1. PR01IAEA	PTR32 delta timestamp patch - writing out a .bin file could truncate very long delta times	**X**	

2. PR02IAEA	Add material type and item id to report view column set. Used in overview window		
3. PR03IAEA	IRAP integration support: emulate INCC5 /logLocation flag and fix normalization output label		
4. PR04IAEA	Text results warning and error message output improved; added output of ending comment		
5. PR05IAEA	Fix one INCC5 initial data and transfer binary file compatibility bug by restoring missing field in INCC5 DB analysis_method_rec struct	**X	DB**
6. PR06IAEA	Fix second INCC5 transfer file binary compatibility bug: collar_mode int reverted back to byte	**X**	
7. PR07IAEA	Dual-energy multiplicity method: database update, dialog added		**DB**
8. PR08IAEA	Mixed set of bug fixes, log message tweaks, dialog size and content changes, dev notes	**X**
9. PR09IAEA	LM Filter for PTR-32 bin files: cmd line only with filterLMOutliers flag.
Used to trim out certain outlier events in LM pulse trains,
LMFilterParams flag: interval in µ-seconds (1-64256) and cutoff count level of neutrons, defaults to 140 µ-seconds and 4 neutrons		**DB**
10. PR10IAEA	Added IAEA Dataz file content support, a text-based SR neutron measurement data file format		**DB**
