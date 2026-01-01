Every new year the following source needs updating:     
- bump the year at 
https://github.com/Jackett/Jackett/blob/43cf2590879acc83072f189ae451821effcfa47c/src/Jackett.Test/Common/Indexers/CardigannIndexerHtmlTests.cs#L57   
```C#
            Assert.AreEqual(2024, firstRelease.PublishDate.Year);
``` 
- [ ] done for 2027 (on 31 Dec 2026)
- bump the year at 
https://github.com/Jackett/Jackett/blob/e49d80af54504c3967b61ef0445fda313e950897/src/Jackett.Test/Common/Utils/DateTimeUtilTests.cs#L162    
```C#
            var refDate = new DateTime(2026, 03, 12, 12, 00, 00, DateTimeKind.Local);
```
- [ ] done for 2027 (on 01 Jan 2027)