If you want to request a new tracker, here is the steps to follow :
## 1. Create an issue

Please create a new issue [here](https://github.com/Jackett/Jackett/issues/new) and prefix it with **[REQ]**

> **Warning:** Public trackers are no longer supported ! ([#19](https://github.com/Jackett/Jackett/issues/19) [#119](https://github.com/Jackett/Jackett/issues/119) [#98](https://github.com/Jackett/Jackett/issues/98))

## 2. Invite an user

If subscriptions are closed on your tracker, we will need an invite to be able to work.
So please, get an invite and be ready to invite the staff member who will implement it (@flightlevel, ...)

## 3. Prepare the category mapping

To be able to well integrate your tracker, we will need your help to create the mapping file.
You can find below an exemple for T411.
Please note that commented lines are commented because there is no associated category on the tracker.


```C#
AddCategoryMapping("624", TorznabCatType.Console);
AddCategoryMapping("307", TorznabCatType.ConsoleNDS);
AddCategoryMapping("308", TorznabCatType.ConsolePSP);
AddCategoryMapping("307", TorznabCatType.ConsoleWii);
AddCategoryMapping("309", TorznabCatType.ConsoleXbox);
AddCategoryMapping("309", TorznabCatType.ConsoleXbox360);
AddCategoryMapping("307", TorznabCatType.ConsoleWiiwareVC);
AddCategoryMapping("309", TorznabCatType.ConsoleXBOX360DLC);
AddCategoryMapping("308", TorznabCatType.ConsolePS3);
AddCategoryMapping("239", TorznabCatType.ConsoleOther);
AddCategoryMapping("245", TorznabCatType.ConsoleOther);
AddCategoryMapping("246", TorznabCatType.ConsoleOther);
AddCategoryMapping("626", TorznabCatType.ConsoleOther);
AddCategoryMapping("628", TorznabCatType.ConsoleOther);
AddCategoryMapping("630", TorznabCatType.ConsoleOther);
AddCategoryMapping("307", TorznabCatType.Console3DS);
AddCategoryMapping("308", TorznabCatType.ConsolePSVita);
AddCategoryMapping("307", TorznabCatType.ConsoleWiiU);
AddCategoryMapping("309", TorznabCatType.ConsoleXboxOne);
AddCategoryMapping("308", TorznabCatType.ConsolePS4);
AddCategoryMapping("631", TorznabCatType.Movies);
AddCategoryMapping("631", TorznabCatType.MoviesForeign);
AddCategoryMapping("455", TorznabCatType.MoviesOther);
AddCategoryMapping("633", TorznabCatType.MoviesOther);
AddCategoryMapping("631", TorznabCatType.MoviesSD);
AddCategoryMapping("631", TorznabCatType.MoviesHD);
AddCategoryMapping("631", TorznabCatType.Movies3D);
AddCategoryMapping("631", TorznabCatType.MoviesBluRay);
AddCategoryMapping("631", TorznabCatType.MoviesDVD);
AddCategoryMapping("631", TorznabCatType.MoviesWEBDL);
AddCategoryMapping("395", TorznabCatType.Audio);
AddCategoryMapping("623", TorznabCatType.AudioMP3);
AddCategoryMapping("400", TorznabCatType.AudioVideo);
AddCategoryMapping("402", TorznabCatType.AudioVideo);
AddCategoryMapping("405", TorznabCatType.AudioAudiobook);
//AddCategoryMapping("1", TorznabCatType.AudioLossless);
AddCategoryMapping("403", TorznabCatType.AudioOther);
AddCategoryMapping("642", TorznabCatType.AudioOther);
//AddCategoryMapping("1", TorznabCatType.AudioForeign);
AddCategoryMapping("233", TorznabCatType.PC);
AddCategoryMapping("236", TorznabCatType.PC);
//AddCategoryMapping("1", TorznabCatType.PC0day);
//AddCategoryMapping("1", TorznabCatType.PCISO);
AddCategoryMapping("235", TorznabCatType.PCMac);
AddCategoryMapping("627", TorznabCatType.PCPhoneOther);
AddCategoryMapping("246", TorznabCatType.PCGames);
AddCategoryMapping("625", TorznabCatType.PCPhoneIOS);
AddCategoryMapping("625", TorznabCatType.PCPhoneAndroid);
AddCategoryMapping("639", TorznabCatType.TV);
AddCategoryMapping("433", TorznabCatType.TV);
AddCategoryMapping("639", TorznabCatType.TVWEBDL);
AddCategoryMapping("433", TorznabCatType.TVWEBDL);
AddCategoryMapping("639", TorznabCatType.TVFOREIGN);
AddCategoryMapping("433", TorznabCatType.TVFOREIGN);
AddCategoryMapping("639", TorznabCatType.TVSD);
AddCategoryMapping("433", TorznabCatType.TVSD);
AddCategoryMapping("639", TorznabCatType.TVHD);
AddCategoryMapping("433", TorznabCatType.TVHD);
AddCategoryMapping("635", TorznabCatType.TVOTHER);
AddCategoryMapping("636", TorznabCatType.TVSport);
AddCategoryMapping("637", TorznabCatType.TVAnime);
AddCategoryMapping("634", TorznabCatType.TVDocumentary);
//AddCategoryMapping("1", TorznabCatType.XXX);
//AddCategoryMapping("1", TorznabCatType.XXXDVD);
//AddCategoryMapping("1", TorznabCatType.XXXWMV);
//AddCategoryMapping("1", TorznabCatType.XXXXviD);
//AddCategoryMapping("1", TorznabCatType.XXXx264);
//AddCategoryMapping("1", TorznabCatType.XXXOther);
//AddCategoryMapping("1", TorznabCatType.XXXImageset);
//AddCategoryMapping("1", TorznabCatType.XXXPacks);
AddCategoryMapping("340", TorznabCatType.Other);
AddCategoryMapping("342", TorznabCatType.Other);
AddCategoryMapping("344", TorznabCatType.Other);
AddCategoryMapping("391", TorznabCatType.Other);
AddCategoryMapping("392", TorznabCatType.Other);
AddCategoryMapping("393", TorznabCatType.Other);
AddCategoryMapping("394", TorznabCatType.Other);
AddCategoryMapping("234", TorznabCatType.Other);
AddCategoryMapping("638", TorznabCatType.Other);
AddCategoryMapping("629", TorznabCatType.Other);
//AddCategoryMapping("1", TorznabCatType.OtherMisc);
//AddCategoryMapping("1", TorznabCatType.OtherHashed);
AddCategoryMapping("408", TorznabCatType.Books);
AddCategoryMapping("404", TorznabCatType.BooksEbook);
AddCategoryMapping("406", TorznabCatType.BooksComics);
AddCategoryMapping("407", TorznabCatType.BooksComics);
AddCategoryMapping("409", TorznabCatType.BooksComics);
AddCategoryMapping("410", TorznabCatType.BooksMagazines);
//AddCategoryMapping("1", TorznabCatType.BooksTechnical);
//AddCategoryMapping("1", TorznabCatType.BooksOther);
//AddCategoryMapping("1", TorznabCatType.BooksForeign);
```