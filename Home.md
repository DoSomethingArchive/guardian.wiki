#Roadmap

## Guardian

### Authentication
* [ ] Login/logout Northstar

### Campaigns
* [ ] Paginated request for campaign list
* [ ] Filter campaigns by taxonomy term, status

### Campaign
* [ ] Paginated request for campaign gallery
* [ ] Filter gallery by status (Status, Flagged/Promoted Reasons) 

### Inbox
* [ ] Post review
* [ ] Paginated request
* [ ] Popup for Flagged/Promoted reason
* [ ] Number of pending Items / don't allow Skip until reviewed?
     * [ ] Status for `needs investigation`? Or simply allow skip

### Profile
* [ ] Remove hardcoded user country
* [ ] Remove dummy member since date
* [ ] Messages button
* [ ] Flag User

### Reviewer
* [ ] List of all Reportbacks reviewed

### General
* [ ] SlothKit DS Networking library
* [ ] DRY Loading / No results views

## Phoenix

### GET `reportbacks`
* [ ] `why_participated`
* [ ] Query param to filter by status (only display `flagged` in initial Inbox load)
* [ ] Reviewer info (reviewer, timestamp)
* [ ] Log info (updates)
* [ ] Reportback source

### PUT `reportbacks` / `reportback-items`
We could potentially connect directly to the MySQL DB to avoid building new `PUT` endpoints... but if we go for it:
* We need to post `status` -- but do we want to also post the Reviewer ID and timestamp, or should Phoenix auto-populate?