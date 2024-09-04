## Overview

Need to pull [SA360 Reports](https://developers.google.com/search-ads/reporting/api/reference/rest) in bulk, this is the workflow that does it.  It even lets you specify multiple agencies in a single pull. The SA360 API has recently pivoted to a [Discovery Document based API](https://developers.google.com/search-ads/reporting/api/reference/rest), which is good news, we no longer need custom connectors.
 
## Execution

```
import argparse
import textwrap

from bqflow.util.google_api import API
from bqflow.util.configuration import Configuration


if __name__ == '__main__':
  parser = argparse.ArgumentParser(
    formatter_class=argparse.RawDescriptionHelpFormatter,
    description=textwrap.dedent('''\
      Simple example of calling the new SA360 API.
      Example: python sa_example.py -u ~/Documents/user.json -cid 307323269 -lid 307323269 -q "SELECT customer.id FROM customer"
  '''))

  parser.add_argument('-login_id', '-lid', help='SA360 login identifier.', required=False, default=None)
  parser.add_argument('-query', '-q', help='SA360 query.', required=True, default=None)
  parser.add_argument('--project', '-p', help='Cloud ID of Google Cloud Project.', default=None)
  parser.add_argument('--service', '-s', help='Path to SERVICE credentials json file.', default=None)
  parser.add_argument('--client', '-c', help='Path to CLIENT credentials json file.', default=None)
  parser.add_argument('--user', '-u', help='Path to USER credentials json file.', default=None)

  args = parser.parse_args()

  config = Configuration(
    project=args.project,
    service=args.service,
    client=args.client,
    user=args.user
  )

  api = {
    'api':'searchads360',
    'version': 'v0',
    'auth': 'service' if args.service else 'user',
    'iterate':True
  }

  if args.login_id:
    api['headers'] = { 'login-customer-id':args.login_id }

  count = 0
  for customer in API(config, api).customers().listAccessibleCustomers().execute():
    count += 1
    print('CUSTOMER:', customer)

    for row in API(config, api).customers().searchAds360().search(
      customerId=customer.replace('customers/', ''),
      body={'query': args.query}
    ).execute():
      print('QUERY:', row)

  if not count:
    print('No Customers')
```