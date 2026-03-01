# Entity Framework Core - Migration Guide (Package Manager Console)
Describes how to create and apply Entity Framework Core migrations using the **Package Manager Console**.
1. Open **Tools -> NuGet Package Manager -> Package Manager Console**
2. Set the **Default Project** to `StatWeaver.Engine.Infrastructure`
3. If this is the first migration run:<br>
`Add-Migration`
4. After each change to the **domain model / entity classes / DbContext configuration**, create a new migration<br>
`Add-Migration <DescriptiveMigrationName>`
5. Apply the migration to the database:<br>
`Update-Database`