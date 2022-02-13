## Creating the database
```sql
SET ANSI_NULLS OFF
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Vehicles](
	[Id] INT NOT NULL IDENTITY PRIMARY KEY,
	[Name] VARCHAR(100) NOT NULL,
	[ImageName] VARCHAR(100) NOT NULL,
	[Description] VARCHAR(2000) NOT NULL
) ON [PRIMARY]
GO
```

## Inserting example data into the database
```sql
INSERT INTO [dbo].[Vehicles]
([Name], [ImageName], [Description])
VALUES
('Ford Taurus', 'ford-taurus', 'The best car ever made, second only to the wagon edition.'),
('Honda Civic', 'honda-civic', 'Survives for longer than 100,000 miles.'),
('Jeep Rubicon', 'jeep-rubicon', 'Cool looking car, expensive parts.'),
('Tesla Model 3', 'tesla-model3', 'Electric vehicle, still not quite affordable.')
```

## The resulting table
![image](https://user-images.githubusercontent.com/3649560/153776865-500dbbc5-0e88-42ab-99a4-557b667a4cde.png)
