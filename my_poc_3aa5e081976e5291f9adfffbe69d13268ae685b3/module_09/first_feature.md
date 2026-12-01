
# 🏅 Available Gig Board

View available gigs that people offer or request.

## 📋 Available gigs

```csv
id,side,what,description,when,price,unit,by,taken_by
g1,offer,Logo design,Simple two-color logo,Dec 1,80,dollars,Jordan,
g2,request,Logo design,Logo for a bake sale flyer,Dec 1,60,dollars,Alex,
g3,offer,Flyer text,Short catchy flyer text,Nov 30,25,dollars,Casey,
g4,request,Flyer text,Words for a club flyer,Nov 30,30,dollars,Taylor,
g5,offer,Move-in help,Help moving furniture,Saturday,60,minutes,Sam,
g6,request,Spreadsheet lesson,Learn how to make a chart,Tuesday,1,hour,Tom,
```
{: .dataset #listing }

[Available gigs](#)
{: .datagrid #my_list source="listing" }

[Selected listing](#)
{: .form #my_form master="my_list" }

[🤝 Take it](#)
{: .button #take }
```python
listing = button.page.my_list.row
if not listing.taken_by:
    listing.taken_by = button.me()
```
{: .onclick }

## 🧪 My proof

```gherkin
Feature: My first feature
  Scenario: I display the list
    When I display the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    :::
    Then I see its listings
    :::python
    assert self.list.row_count > 0, "your list is empty — ask Bill for your listings, page 2"
    :::

  Scenario: I take one
    Given an open listing, picked in the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    takers: list = [str(t or "").strip() for t in self.list.source.values("taken_by")]
    assert takers, "your list is empty — ask Bill for your listings, page 2"
    assert "" in takers, "every listing is taken already"
    self.list.select(takers.index("") + 1)
    :::
    When I take it
    :::python
    take = getattr(self.page, "take", None)
    assert take, "no 🤝 Take it button yet — page 3"
    take.click()
    :::
    Then it is taken
    :::python
    assert str(self.list.row.taken_by or "").strip(), "the listing is still open — your button wrote no name (signed in?)"
    :::
```
{: .feature #feature_01 visible="true" status="pending" }
