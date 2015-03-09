## 1.Create Linq Query from XML : 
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

### Xml file "search.xml" : 
	<Query>
		<AndGroup>
			<Criteria Left="Foo" Operator="Contains" Right="Test"/>
			<Criteria Left="Bar" Operator="Equals" Right="Hello World!"/>
		</AndGroup>
		<AndGroup>
			<Criteria Left="Bar" Operator="StartsWith" Right="Hi"/>
		</AndGroup>
	</Query>

#### C# code : 
	// datas initializations
	var datas = InitializeDatas();

	// Initialization of the Query from XML File
	var elem = XElement.Load(@".\search.xml");
	var query = new Query(elem);Create a query from XML

	// Build and execute expression
	var queryResult = QueryHelper.GetExpression(datas.AsQueryable(), query).ToList();

	// Write result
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