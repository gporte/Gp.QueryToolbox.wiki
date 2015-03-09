### Initialize datas : 
	private static List<TestFault> InitializeDatas() {
		var result = new List<TestFault>();
		
		result.Add(new TestData { Foo = "TestFoo", Bar = "Hello World!", Description="OK1" });
		result.Add(new TestData { Foo = "Footest", Bar = "Hello World!", Description = "OK2" });
		result.Add(new TestData { Foo = "Foo", Bar = "Hi World!", Description = "OK3" });
		result.Add(new TestData { Foo = "Test", Bar = "Hi World!", Description = "OK4" });
		result.Add(new TestData { Foo = "Test", Bar = "Hola Mundo!", Description = "KO" });
		
		return result;
	}

#### C# code : 
	// Initialization of the Query from Code
	var grp = new AndGroup();
	grp.AddCriteria(new Criteria { Property = "Foo", Operator = Op.Contains, Value = "Test" });
	grp.AddCriteria(new Criteria { Property = "Bar", Operator = Op.Equals, Value = "Hello World!" });

	var grp2 = new AndGroup();
	grp2.AddCriteria(new Criteria { Property = "Bar", Operator = Op.StartsWith, Value = "Hi" });

	var query = new Query();
	query.AddAndGroup(grp);
	query.AddAndGroup(grp2);

	// Build and execute expression
	var queryResult = QueryHelper.GetExpression(datas.AsQueryable(), query).ToList();

	Console.WriteLine(query.ToString());
	Console.WriteLine(string.Format("{0} founded : ", queryResult.Count));

	foreach (var result in queryResult) {
		Console.WriteLine(result.Description);
	}

	Console.ReadKey();

#### Result : 
	(Foo Contains Test AND Bar Equals Hello World!) OR (Bar StartsWith Hi)
	4 founded
	OK1
	OK2
	OK3
	OK4