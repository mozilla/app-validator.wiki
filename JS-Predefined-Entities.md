The JS engine has a simulated DOM. Each of the entries in this DOM are referred to as entities, and are handled by the engine differently than standard literal values. Unlike other values and objects that are defined within the AST tree, entities are pre-populated with values. They--by default--cannot be modified. A wide array of properties and characteristics can be given to entities to allow them to dynamically and predictably interact with the rest of the JS engine.

## GLOBAL_ENTITIES

`GLOBAL_ENTITIES` is the object which holds the "global scope" of entities. When the JS engine cannot find an identifier in the global scope of the current program's execution, it looks in this `dict` for the identifier being queried for.

Each entity is itself `dict`, with each key being a property.

Entities in `GLOBAL_ENTITIES` are not copied when they are referenced, meaning that any unintended changes to the internal state of a global entity anywhere in the engine will result in a change across all other global entities of that type.

## Properties

Properties are keys on the entity `dict`s.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr>
<td>readonly</td>
<td><b>bool:</b> <code>False</code> allows the entity to be the l-value of an assignment*.</td>
</tr>
<tr>
<td>overwriteable</td>
<td><em>Should not be used in <code>GLOBAL_ENTITIES</code></em><br />
<b>bool:</b> <code>True</code> defines instances of the entity as aliases.</td>
</tr>
<tr>
<td>return</td>
<td><b>lambda:</b> Prototype: (wrapper=ast node, arguments=ast argument list, t=<code>traverser</code>)<br />
Lambdas should return a <code>JSWrapper</code> object that is returned when the entity is called as a function.</td>
</tr>
<tr>
<td>value</td>
<td><b>dict:</b> Keys are member names, values are the members' entity <code>dict</code>s.<br />
<b>lambda:</b> Prototype: (t=<code>traverser</code>)<br />
Lambdas should return an entity <code>dict</code> that the current entity is evaluated to.</td>
</tr>
<tr>
<td>literal</td>
<td><b>lambda:</b> (t=<code>traverser</code>)<br />
Lambdas should return a <code>JSWrapper</code> object that should be returned when the object is simplified to its literal value.</td>
</tr>
<tr>
<td>new</td>
<td><b>lambda:</b> (<code>traverser</code>, <code>node</code>, <code>new_element</code>)<br />
Lambdas should return a <code>JSWrapper</code> object that should replace the output of `new Foo()`</td>
</tr>
<tr>
<td>typeof</td>
<td><b>string:</b> If present, this will be the output of `typeof foo` where `foo` is the global object.</td>
</tr>
<tr>
<td>undefined</td>
<td><b>bool:</b> If present and truthy, this value will be of type "undefined".</td>
</tr>
</table>