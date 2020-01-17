imports
```python
import importlib.util
import ntpath
from typing import List
import pandas
import plac

from outline.headerfooter import remove_headers_footers
from outline.node import Node, set_levels, to_nodes, filter_valid_nodes, dedupe_nodes
from outline.patternmatch import find_matches
from outline.textutil import clean, get_base_file_name
```
boiler plate for custom module load in 
```python
@plac.annotations(
    file=("File", "option", "file", str),
    custom_module=("Custom Module", "option", "custom_module", str)
)
```
beggining of MAIN
```python
def main(file=None, custom_module=None):
    
    # Get the base name for the file and the custom module (e.g. dir/File.txt -> File)
    base_file_name = get_base_file_name(file) # a function from textutil, returns a string
    # parameter that gets passed in is what you edit in config file
    # from config file is where you pass in file
    module_name = get_base_file_name(custom_module)
    
    # Loads in the custom module (not quite sure how this block works but it's boilerplate):
    spec = importlib.util.spec_from_file_location(module_name, custom_module)
    module = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(module)

    # Load in the different regular expressions from the custom module (first function with regexes):
    pattern_sets = module.get_patterns()
```
patternsets is a list of [PatternSet](patternet) objects
```python
    with open(file) as f:
        # Create a list of each of the lines in the document:
        lines = f.readlines()
        
        # Clean up each of the lines:
        lines = clean(lines)                    # clean() is found in textutil.py
```
clean is blah blah blah
```python
        lines = remove_headers_footers(lines)   # remove_headers_footers() is in headerfooter.py
```
remove_headers_footers is blah blah
```python
        # Put the line breaks back in, then clean again based on the custom module:
        text = "\n".join(lines)
        text = module.custom_clean(text)
```
module.custom_clean() is blah blah
```python
        # Find all of the matches in the document to the regexes we defined as pattern sets:
        matches = find_matches(text, pattern_sets)
```
find_matches is blah blah
```python
        # Convert our list of Matches into a list of Nodes:
        nodes: List[Node] = to_nodes(matches)
```
nodes is a list of node objects where node objects have xyz
to_nodes is blah blah
```python
        
        # Determine which of these are valid and not duplicates:
        valid_nodes = filter_valid_nodes(pattern_sets, nodes)
```
filter_valid_nodes is blah blah
```python
        valid_nodes = dedupe_nodes(len(pattern_sets), valid_nodes)
```
dedupe_nodes is blah blah
```python
        # Set the levels for each valid Node:
        set_levels(valid_nodes, 0)
```
set_levels is blah blah
```python
        print(valid_nodes)
        
        # Make a list of all the valid Nodes in dictionary form:
        dicts = [node.asdict() for node in valid_nodes]
        
        # Turn the dictionaries into a DataFrame and output it as a CSV file:
        df = pandas.DataFrame(dicts)
        output_file = base_file_name + '.csv'
        df.to_csv(output_file, index=False)


if __name__ == '__main__':
    plac.call(main)
```