# Filtering
When browsing curated data within the tables of the IMS, you can choose to filter the results in order to distil large datasets down to manageable sets. For example, when browsing a set of curated **Protein-Protein** interactions, you might want limit the data to only a single bait and single experimental system. This is accomplished via our smart search filter field shown below:

![Smart Search Filter Field](http://i.imgur.com/Nz59wV7.jpg)

## Basic Filtering Options
If you type a simple phrase into the smart search filter field (shown above), and then click on the _**Filter button**_ to the right of it, you will be performing a search across all fields for the displayed records. This includes all visible fields (such as Bait, Prey, State, etc shown above) and hidden fields (those shown only via popup in the attributes column). This is a very simple search, designed for quick use to limit the number of records displayed. 

**Example:**
Typing in: _"Rescue"_ as a basic filtering option would return records with an experimental system of Synthetic Rescue, records with notes containing the word rescue, and even ontology term mappings with rescue in their name such as "partial rescue". 

## Advanced Filtering Options
Curated records may also be filtered using a more advanced syntax, allowing you to target your searches to individual columns and data fields. In square brackets in the header of the table, you will see terms such as [#B] or [@ES] or [@ATB] or [#S] to name a few. These are known as **search tags** and they can be used to limit your search to a field in the data records. Search tags that begin with a **hash (#)** are direct fields and participant fields while those that begin with an **at-symbol (@)** are references to attributes. These can be combined in any way you choose to filter your results into a more manageable set. So for instance, an entry of **#B:MRM1** would filter the table to show only **Baits** named **MRM1**. If you want to search on a term with multiple words, you need to wrap the entire search term in quotes such as "@ES:Synthetic Lethal"

The following are some examples of advanced searches:

* 