# Reflective XML
Reflective XML allows you to create XML documents that specify rules to change another XML document. The most common purpose for this is to add custom LOC entries for your mod.

## Creating an RXML file
To create an RXML file, you can create a new file in the same directory as the XML document you wish to modify, but in your own custom path within your mod, and with a `.rxml` extension instead of `.xml`. For instance, if you want to modify `Vanilla/Loc/English.xml`, you would create a new file at `Mod/Loc/English.rxml`.

## Writing your RXML file
All RXML files must start with the `<Reflect>` tag. This tells NKHook that everything inside are rules for modifying another XML document.
```
<Reflect>
<!-- RXML code inside -->
</Reflect>
```

### The `<Select>` tag
The `<Select>` tag is used to select a node in the document you wish to modify. For example, you may have a document that looks like the following:
```
<LocData>
	<Language>
		...
		<T id="LOC_DartMonkey_TOWER" l="0">Dart Monkey</T>
		...
	</Language>
</LocData>
```
If you wanted to modify the `<Language>` tag section in the example above, you would use the `<Select>` tag to select it.
```
<Reflect>
	<Select node="LocData">
		<Select node="Language">

		<!-- RXML code inside -->

		</Select>
	</Select>
</Reflect>
```
If you want to select a specific node out of many identical nodes, such as the Dart Monkey's `<T>` node, you could use the `match` and `with` parameters like such:
```
<Reflect>
	<Select node="LocData">
		<Select node="Language">
			<Select node="T" match="id" with="LOC_DartMonkey_TOWER">
			<!-- RXML code inside -->
			</Select>
		</Select>
	</Select>
</Reflect>
```

### The `<Delete>` tag
The `<Delete>` tag deletes the currently selected node from the document. For example, you may have a document like the following:
```
<LocData>
	<Language>
		...
		<T id="LOC_DartMonkey_TOWER" l="0">Dart Monkey</T>
		...
	</Language>
</LocData>
```
To delete that specific T node in the XML document, you could select the Dart Monkey's node just like before:
```
<Reflect>
	<Select node="LocData">
		<Select node="Language">
			<Select node="T" match="id" with="LOC_DartMonkey_TOWER">
			<Delete></Delete>
			</Select>
		</Select>
	</Select>
</Reflect>
```
And then put a `<Delete>` tag inside. This will cause that specific node to be deleted.

### The `<Insert>` tag
The `<Insert>` tag is one of the more useful RXML operations. This tag allows you to create new nodes in the target document. If you wanted to add a new `<T>` node to the document, you could do the following:
```
<Reflect>
	<Select node="LocData">
		<Select node="Language">
			<Insert node="T" id="LOC_FlameThrower_TOWER" l="0">Flame Thrower</Insert>
		</Select>
	</Select>
</Reflect>
```
This will add a new node as follows:
```
<LocData>
	<Language>
		...
		<T id="LOC_DartMonkey_TOWER" l="0">Dart Monkey</T>
		...
		<T id="LOC_FlameThrower_TOWER" l="0">Flame Thrower</T>
	</Language>
</LocData>
```

### The `<Replace>` tag
This tag is used to *replace attributes* of a node - not replace it entirely. This is because if you want to replace a node entirely, you can simply delete it and insert a new version instead. The `<Select>` tag has optional `match` and `with` attributes - however, these are required for the `<Replace>` tag.
The `match` attribute specifies which attribute of the selected node is to be replaced. The `with` attribute specifies what the attribute is meant to be replaced with. For example:
```
<LocData>
	<Language>
		...
		<T id="LOC_DartMonkey_TOWER" l="0">Dart Monkey</T>
		...
	</Language>
</LocData>
```
To replace the `"LOC_DartMonkey_TOWER"` with a new ID, you could do the following:
```
<Reflect>
	<Select node="LocData">
		<Select node="Language">
			<Select node="T" match="id" with="LOC_DartMonkey_TOWER">
			<Replace match="id" with="LOC_NotDart_TOWER"></Replace>
			</Select>
		</Select>
	</Select>
</Reflect>
```
This would result in:
```
<LocData>
	<Language>
		...
		<T id="LOC_NotDart_TOWER" l="0">Dart Monkey</T>
		...
	</Language>
</LocData>
```