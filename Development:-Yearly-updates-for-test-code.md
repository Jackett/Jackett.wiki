Every new year the following source needs updating:     
- bump the year at 
https://github.com/Jackett/Jackett/blob/43cf2590879acc83072f189ae451821effcfa47c/src/Jackett.Test/Common/Indexers/CardigannIndexerHtmlTests.cs#L57   
```C#
            Assert.AreEqual(2023, firstRelease.PublishDate.Year);
``` 
- [x] done for 2025 (on 31 Dec 2024)
- bump the year at 
https://github.com/Jackett/Jackett/blob/0c1e3bec442832fb0985d180f26cdf59baed6e36/src/Jackett.Test/Common/Utils/DateTimeUtilTests.cs#L162    
```C#
            var refDate = new DateTime(2024, 03, 12, 12, 00, 00, DateTimeKind.Local);
```
- [ ] to do for 2025 (on 01 Jan 2025)