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
    # gets base name e.g file.txt -> file
    base_file_name = get_base_file_name(file)
    module_name = get_base_file_name(custom_module)

    #this block imports source file directly "use following recipe" from documentation
    spec = importlib.util.spec_from_file_location(module_name, custom_module)
    module = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(module)

    #gets patterns from custom module .py (first function with regex)
    pattern_sets = module.get_patterns()

    with open(file) as f:
        lines = f.readlines()

        lines = clean(lines)
        lines = remove_headers_footers(lines)

        text = "\n".join(lines)
        text = module.custom_clean(text)

        matches = find_matches(text, pattern_sets)

        nodes: List[Node] = to_nodes(matches)

        valid_nodes = filter_valid_nodes(pattern_sets, nodes)
        valid_nodes = dedupe_nodes(len(pattern_sets), valid_nodes)

        set_levels(valid_nodes, 0)
        #print(valid_nodes)

        dicts = [node.asdict() for node in valid_nodes]

        df = pandas.DataFrame(dicts)
        output_file = base_file_name + '.csv'

        df.to_csv(output_file, index=False)


if __name__ == '__main__':
    plac.call(main)
```