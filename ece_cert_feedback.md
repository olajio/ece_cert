#### Post ECE attempt personal feedback

General notes:
- environment is kind of laggy - recommend you keep your tabs to a minimum (I had 20+ and it started lagging)
	- I started clearing my tabs after each task was complete
- recommend using a large monitor (ultrawide is preferable) to be able to quickly reference things
	- I probably lost like 5-10 min of total time working off a small screen :(
- scan ahead and knock out the easy questions
- if you find yourself struggling with 1 question pivot and come back to it

##### Tough question 1

the below query returns 1267 hits

```
GET movie_data/_search
{
  "query": {
    "match": {
      "title": "the"
    }
  }
}
```

reindex movie_data to a new index called task2
keep all original field mappings and data types from movie_data
the above query should return 0 hits after the reindex

Comments:

I had no clue how to do this one - I thought maybe doing something like this which I found here - https://www.elastic.co/guide/en/elasticsearch/reference/8.12/docs-reindex.html#docs-reindex-routing

```
POST _reindex
{
  "source": {
    "index": "source",
    "query": {
      "match": {
        "company": "cat"
      }
    }
  },
  "dest": {
    "index": "dest",
    "routing": "=cat"
  }
}
```


##### Tough question 2

literally had an AHA moment about 10 min before the exam expired - 100% sure I got this one right

- based on an "inspections" index take the following 4 fields in order and concatenate them into a field called `complete_address`
	- `street_number`
	- `street_name`
	- `neighborhood`
	- `zipcode`
- update the source of the inspections index

- my solution was to use an ingest pipeline with the script processor and then do an update by query

painless - `ctx['complete_address'] = ctx['street_number'] + " " + ctx['street_name'] + " " + ctx['neighborhood'] + " " + ctx['zipcode']`

```

GET _ingest/pipeline/task3
{
  "task3": {
    "processors": [
      {
        "script": {
          "source": """ctx['complete_address'] = ctx['street_number'] + " " + ctx['street_name'] + " " + ctx['neighborhood'] + " " + ctx['zipcode']"""
        }
      }
    ]
  }
}

POST inspections/_update_by_query?pipeline=task3
```

##### Tough question 3

search the inspections index for the fields `item`, `item_description`, and `category` that contain `fire`
- I took this as a `dis_max` query - hopeful I at least got partial credit for getting that right

boost the score of hits that contain `item_decription` to 2
- was spending way too much time on this
- I set the boost to 2 on the dis max query and was going to try to set the negative boost to `0.5` for the `item` and `category` fields, but everytime I tried it I kept getting syntax errors :(

calculate the score as the total of all returned hits
- rescore API?
- had no clue how to do this

Search template question
- name the search template task4
- search for the field title with the parameter search_term
- highlight matched field with `<strong>` and `</strong>`
- run a search with the search term as star. return 0 hits

##### other questions

- async search question
- from the last week, show the me the average of x (date histogram with aggregation)
- airline data - return the highest average of miles flown by airline. Post the airline with the highest average in the field below as the answer
