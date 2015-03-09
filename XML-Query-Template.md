## XML : 
	<Query>
		<AndGroup>
			<Criteria Left="Foo" Operator="Contains" Right="Test"/>
			<Criteria Left="Bar" Operator="Equals" Right="Hello World!"/>
		</AndGroup>
		<AndGroup>
			<Criteria Left="Bar" Operator="StartsWith" Right="Hi"/>
		</AndGroup>
	</Query>

## Linq Equivalent : 
	dataCollection
		.Where(x => x.Foo.Contains("Test") && x.Bar == "Hello World!")
		.Union(x => x.Bar.StartsWith("Hi"))