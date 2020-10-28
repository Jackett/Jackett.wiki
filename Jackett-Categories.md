The Categories that Jackett provides are made up as follows:   
- The base source is from [nZEDb](https://github.com/nZEDb/nZEDb/blob/b485fa326a0ff1f47ce144164eb1f070e406b555/resources/db/schema/data/10-categories.tsv)    
- Except that the x999 _Other_ subcategories are ignored.    
- Then the categories from [Newznab](https://newznab.readthedocs.io/en/latest/misc/api/#predefined-categories) override the list
- And finally we add our own _Other_ subcategories in the gaps left from both lists.

The current list is as follows     
```
id	title		parentid      
1000	Console	      
1010	NDS		1000      
1020	PSP		1000     
1030	Wii		1000     
1040	XBox		1000     
1050	XBox 360	1000     
1060	Wiiware		1000     
1070	XBox 360 DLC	1000     
1080	PS3		1000     
1090	Other		1000     
1110	3DS		1000     
1120	PS Vita		1000     
1130	WiiU		1000     
1140	XBox One	1000     
1180	PS4		1000     
     
2000	Movies	     
2010	Foreign		2000     
2020	Other		2000     
2030	SD		2000     
2040	HD		2000     
2045	UHD		2000     
2050	BluRay		2000     
2060	3D		2000     
2070	DVD		2000     
2080	WEB-DL		2000     
     
3000	Audio	     
3010	MP3		3000     
3020	Video		3000     
3030	Audiobook	3000     
3040	Lossless	3000     
3050	Other		3000     
3060	Foreign		3000     
     
4000	PC	     
4010	0day		4000     
4020	ISO		4000    
4030	Mac		4000     
4040	Mobile-Other	4000     
4050	Games		4000     
4060	Mobile-iOS	4000     
4070	Mobile-Android	4000     
     
5000	TV	     
5010	WEB-DL		5000     
5020	Foreign		5000     
5030	SD		5000     
5040	HD		5000     
5045	UHD		5000     
5050	Other		5000     
5060	Sport		5000     
5070	Anime		5000     
5080	Documentary	5000      
      
6000	XXX	      
6010	DVD		6000      
6020	WMV		6000      
6030	XviD		6000      
6040	x264		6000     
6045	UHD		6000     
6050	Pack		6000     
6060	ImageSet	6000     
6070	Other		6000    
6080	SD		6000    
6090	WEB-DL		6000     
     
7000	Books	     
7010	Mags		7000     
7020	EBook		7000     
7030	Comics		7000     
7040	Technical	7000     
7050	Other		7000     
7060	Foreign		7000     
    
8000	Other	      
8010	Misc		8000    
8020	Hashed		8000     
    
100000-	Custom    
```