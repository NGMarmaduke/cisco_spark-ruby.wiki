# CiscoSpark::Person
[API reference](https://developer.ciscospark.com/resource-people.html)

## Class methods
### all_by_email
Search all people by email, 

```ruby
people = CiscoSpark::Person.all_by_email('nickpmaher@gmail.com', max: 5)
=> #<CiscoSpark::Collection>
```

### all_by_name
Search all people by display name

```ruby
people = CiscoSpark::Person.all_by_name('Nick', max: 5)
=> #<CiscoSpark::Collection>
```

### fetch_all
Fetches all records for a given model, returns a `CiscoSpark::Collection`
Accepts any parameters that the API allows.

```ruby
people = CiscoSpark::Person.fetch_all(max: 5)
=> #<CiscoSpark::Collection>
```

### fetch
Fetches a single record for the given resource ID, returns an instance
Accepts any parameters that the API allows.

```ruby
person = CiscoSpark::Person.fetch('Y2lzY...', show_sip_address: true)
=> #<CiscoSpark::Person>
```

### create
Creates a resource with given attributes, returns an instance
Accepts any parameters that the API allows.

```ruby
person = CiscoSpark::Person.create(email: 'example@example.com')
=> #<CiscoSpark::Person>
```

### update
Updates a resource with given attributes, returns an instance
Accepts any parameters that the API allows.

```ruby
person = CiscoSpark::Person.update('Y2lzY...', email: 'other@example.com')
=> #<CiscoSpark::Person>
```

### destroy
Destroys a resource with the given ID, returns an boolean to indicate success
Accepts any parameters that the API allows.

```ruby
room = CiscoSpark::Person.destroy('Y2lzY...')
=> true
```

### parse_collection
Parses a valid JSON string or a ruby hash/array into a collection of models.
This is useful for processing data received from a webhook etc.

```ruby
json_string = '{"items": [{ "id": "Y2lzY...", "key": "value" }]}'
people = CiscoSpark::Person.parse_collection(json_string)
=> #<CiscoSpark::Collection>
```

### parse
Parses a valid JSON string or a ruby hash/array into a model.
This is useful for processing data received from a webhook etc.

```ruby
json_string = '{ "id": "Y2lzY...", "key": "value" }'
room = CiscoSpark::Person.parse(json_string)
=> #<CiscoSpark::Person>
```

## Instance methods

### memberships
Get all memberships for person

```ruby
person = CiscoSpark::Person.new(id: 'Y2lz...')
person.memberships(max: 5)
=> #<CiscoSpark::Collection>
```

### persist
You can call persist on an instance to create or update it through the API.
If the instance already has an ID a `PUT` will be made to update the mutable attributes

```ruby
person = CiscoSpark::Person.new(email: 'example@example.com')
person.persist
=> #<CiscoSpark::Person>
```

### fetch
You can call fetch on an instance fetch or refresh an instance

```ruby
person = CiscoSpark::Person.new(id: 'Y2lzY...')
person.fetch
=> #<CiscoSpark::Person>
```

### destroy
You can call destroy on an instance to destroy it through the API

```ruby
person = CiscoSpark::Person.new(id: 'Y2lzY...')
person.destroy
=> true
```

### to_h
Convert a model instance into a hash

```ruby
person = CiscoSpark::Person.fetch('Y2lzY...')
person.to_h
=> Hash
```
