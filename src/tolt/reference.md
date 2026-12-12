# Reference
## EmbedTokens
<details><summary><code>client.embed_tokens.<a href="src/tolt/embed_tokens/client.py">create</a>(...) -> CreateEmbedTokenResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Mint a short-lived, partner-scoped token for the embedded referral dashboard. Safe to send to the browser. With partner (email and program_id, plus your own external_id), the partner is found by external_id, then by email, and created when the program has neither, so one call covers a user's first visit.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.embed_tokens.create()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**partner_id:** `typing.Optional[str]` — Id of an existing partner (part_...). Send this or partner, not both.
    
</dd>
</dl>

<dl>
<dd>

**partner:** `typing.Optional[CreateEmbedTokenRequestPartner]` — Find the partner by external_id or email within the program, or create them (active, with a referral link) when the program has no such partner. Send this or partner_id, not both.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Groups
<details><summary><code>client.groups.<a href="src/tolt/groups/client.py">list</a>(...) -> ListGroupsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists partner groups. Filter by program or by the default group, and page with cursors.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.groups.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListGroupsRequestOrder]` — Ranking direction: desc puts the most recently created or updated rows first.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ListGroupsRequestSort]` — Timestamp to order and page by: created_at follows creation order, updated_at follows each item's most recent change.
    
</dd>
</dl>

<dl>
<dd>

**starting_after:** `typing.Optional[str]` — Continue after a position: the next_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**ending_before:** `typing.Optional[str]` — Page backward from a position: the prev_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Start of a window on when items were created: items created at this time or later are included, for example 2026-01-01T00:00:00Z. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — End of a window on when items were created: only items created before this time are included. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**updated_after:** `typing.Optional[datetime.datetime]` — Only items last changed at or after this moment; with sort=updated_at, use it to fetch what changed since a previous sync.
    
</dd>
</dl>

<dl>
<dd>

**updated_before:** `typing.Optional[datetime.datetime]` — Only items last changed before this moment; pair it with updated_after to fetch what changed in a period.
    
</dd>
</dl>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Text matched anywhere in the group's name, description or public key, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**default:** `typing.Optional[bool]` — true lists only default groups, where new partners are placed unless another group is chosen; false lists the others.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.groups.<a href="src/tolt/groups/client.py">create_group</a>(...) -> CreateGroupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a partner group in a program. Its public_key, the ?group= key of its sign-up link, comes from the name. The subscription plan caps how many groups a program can have.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.groups.create_group(
    program_id="prg_T6z8aRW3XCmvFWP972RKxpAd",
    name="Influencers",
    description="Creators with their own audience",
    website_url="https://example.com/creators",
    is_private=True,
    minimum_payout=10000,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**program_id:** `str` — Id of the program to add the group to (prg_...), as returned when listing programs. The subscription plan caps how many groups a program can have.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — Name of the group, up to 255 characters. It also sets public_key, the `?group=` key of the group's sign-up link: the name in lowercase, with spaces turned into hyphens and anything other than letters, digits and hyphens dropped ("VIP Partners" becomes vip-partners). No two groups in a program can have the same key.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Short description of the group that partners see on its sign-up page, up to 200 characters.
    
</dd>
</dl>

<dl>
<dd>

**website_url:** `typing.Optional[str]` — Website the referral links of the group's partners point to, starting with http:// or https://. Leave it out to use the program's website.
    
</dd>
</dl>

<dl>
<dd>

**is_private:** `typing.Optional[bool]` — true makes people who sign up through the group's link pending until you approve them; invited partners still join as active. Defaults to false.
    
</dd>
</dl>

<dl>
<dd>

**minimum_payout:** `typing.Optional[int]` — Balance a partner in the group must reach before they are paid, as an integer in minor units of the program currency (5000 = 50.00), 0 or more. Above 16777216 it has to be an amount the database stores exactly, such as a round one (20000000). Leave it out to use the program's minimum.
    
</dd>
</dl>

<dl>
<dd>

**is_default:** `typing.Optional[bool]` — true makes this the program's default group, which people join when they sign up without a group link. The previous default group stops being the default. Defaults to false.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.groups.<a href="src/tolt/groups/client.py">get</a>(...) -> GetGroupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a partner group by ID, with the program it belongs to and whether it is the program's default group.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.groups.get(
    id="grp_zUQ8Pt281MsbNDApmDPN3Y2a",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.groups.<a href="src/tolt/groups/client.py">update_group</a>(...) -> UpdateGroupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a partner group. Only the fields you send change. A new name also changes public_key, and a new website moves the short links of the group's partners from the old website to the new one.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.groups.update_group(
    id="grp_zUQ8Pt281MsbNDApmDPN3Y2a",
    description="Standard affiliate commission rates",
    minimum_payout=5000,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Name of the group, up to 255 characters. It also sets public_key, the `?group=` key of the group's sign-up link: the name in lowercase, with spaces turned into hyphens and anything other than letters, digits and hyphens dropped ("VIP Partners" becomes vip-partners). No two groups in a program can have the same key. Renaming changes the key, so sign-up links with the old key no longer lead to this group.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Short description of the group that partners see on its sign-up page, up to 200 characters. null clears it. Changing it also clears the translations added in the dashboard, so partners see this text in every language until new ones are added.
    
</dd>
</dl>

<dl>
<dd>

**website_url:** `typing.Optional[str]` — Website the referral links of the group's partners point to, starting with http:// or https://. null goes back to the program's website. Changing it from one website to another also moves the short links of the group's partners that point to the old website onto the new one: links to the old website's own page go to the new website's page, and links to other pages keep their page. A change of only http/https, www, the domain's letter case or a trailing slash moves no links.
    
</dd>
</dl>

<dl>
<dd>

**is_private:** `typing.Optional[bool]` — true makes people who sign up through the group's link pending until you approve them; invited partners still join as active.
    
</dd>
</dl>

<dl>
<dd>

**minimum_payout:** `typing.Optional[int]` — Balance a partner in the group must reach before they are paid, as an integer in minor units of the program currency (5000 = 50.00), 0 or more. Above 16777216 it has to be an amount the database stores exactly, such as a round one (20000000). null goes back to the program's minimum.
    
</dd>
</dl>

<dl>
<dd>

**is_default:** `typing.Optional[bool]` — true makes this the program's default group, which people join when they sign up without a group link. The previous default group stops being the default. A program always has a default group, so false is refused on the default group: make another group the default instead.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Flows
<details><summary><code>client.flows.<a href="src/tolt/flows/client.py">list</a>(...) -> ListFlowsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists flows. Filter by program, group, campaign, event or active state, and page with cursors.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.flows.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListFlowsRequestOrder]` — Ranking direction: desc puts the most recently created or updated rows first.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ListFlowsRequestSort]` — Timestamp to order and page by: created_at follows creation order, updated_at follows each item's most recent change.
    
</dd>
</dl>

<dl>
<dd>

**starting_after:** `typing.Optional[str]` — Continue after a position: the next_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**ending_before:** `typing.Optional[str]` — Page backward from a position: the prev_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Start of a window on when items were created: items created at this time or later are included, for example 2026-01-01T00:00:00Z. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — End of a window on when items were created: only items created before this time are included. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**updated_after:** `typing.Optional[datetime.datetime]` — Only items last changed at or after this moment; with sort=updated_at, use it to fetch what changed since a previous sync.
    
</dd>
</dl>

<dl>
<dd>

**updated_before:** `typing.Optional[datetime.datetime]` — Only items last changed before this moment; pair it with updated_after to fetch what changed in a period.
    
</dd>
</dl>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**group_id:** `typing.Optional[str]` — Only flows that run for this partner group, by the group id (grp_...) as returned when listing groups.
    
</dd>
</dl>

<dl>
<dd>

**campaign_id:** `typing.Optional[str]` — Only flows that belong to this campaign, by its id as returned when listing campaigns.
    
</dd>
</dl>

<dl>
<dd>

**event:** `typing.Optional[str]` — Only flows triggered by this event, such as transaction_created or lead_created.
    
</dd>
</dl>

<dl>
<dd>

**active:** `typing.Optional[bool]` — true lists only active flows, false only paused flows, which do not run.
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Text matched anywhere in the flow's name or description, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.flows.<a href="src/tolt/flows/client.py">get</a>(...) -> GetFlowResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a flow by ID, with the event it runs on, its conditions and its action: a commission to generate or a group to move the partner to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.flows.get(
    id="flw_fAyK6FQ6EZngabgw8JifzQgN",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Clicks
<details><summary><code>client.clicks.<a href="src/tolt/clicks/client.py">list</a>(...) -> ListClicksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists recorded clicks. Filter by program, partner, link, country, or device, and page with cursors.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.clicks.list(
    country="Canada",
    device="desktop",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListClicksRequestOrder]` — Ranking direction: desc puts the most recently created or updated rows first.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ListClicksRequestSort]` — Timestamp to order and page by: created_at follows creation order, updated_at follows each item's most recent change.
    
</dd>
</dl>

<dl>
<dd>

**starting_after:** `typing.Optional[str]` — Continue after a position: the next_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**ending_before:** `typing.Optional[str]` — Page backward from a position: the prev_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Start of a window on when items were created: items created at this time or later are included, for example 2026-01-01T00:00:00Z. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — End of a window on when items were created: only items created before this time are included. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**updated_after:** `typing.Optional[datetime.datetime]` — Only items last changed at or after this moment; with sort=updated_at, use it to fetch what changed since a previous sync.
    
</dd>
</dl>

<dl>
<dd>

**updated_before:** `typing.Optional[datetime.datetime]` — Only items last changed before this moment; pair it with updated_after to fetch what changed in a period.
    
</dd>
</dl>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**partner_id:** `typing.Optional[str]` — Limit to one partner, by its id (part_...) as returned when listing partners.
    
</dd>
</dl>

<dl>
<dd>

**link_id:** `typing.Optional[str]` — Limit to one referral link, by its id (lnk_...) as returned when listing links.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Filter by the click's stored country, matched exactly (values are not normalized). Clicks recorded by the tracking script store a country name (e.g. `Canada`); clicks created through the API store a 2-letter ISO code (e.g. `CA`). Filter by the exact form you expect.
    
</dd>
</dl>

<dl>
<dd>

**device:** `typing.Optional[str]` — Device type, e.g. `desktop`, `mobile` or `tablet`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.clicks.<a href="src/tolt/clicks/client.py">create</a>(...) -> CreateClickResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records a click on a partner's link from your own server, for visits the browser script cannot see. Identify the source by link_id, by partner_id with an optional link_id, or by the link's param and value; the partner and program are resolved from it. Pass the returned id as click_id when you create the customer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.clicks.create(
    link_id="lnk_mtTeeckFa1vMdvDFXretQNs6",
    country="US",
    device="desktop",
    page="https://example.com/pricing?ref=sam",
    referrer="https://partner.example.com",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**link_id:** `typing.Optional[str]` — The link that was clicked. The partner and program are taken from it.
    
</dd>
</dl>

<dl>
<dd>

**partner_id:** `typing.Optional[str]` — The partner who generated the click. Use it when you know the partner but not the link.
    
</dd>
</dl>

<dl>
<dd>

**param:** `typing.Optional[str]` — The tracking parameter of the link, e.g. `ref`. Send it with value when all you have is the landing URL.
    
</dd>
</dl>

<dl>
<dd>

**value:** `typing.Optional[str]` — The value of the tracking parameter, e.g. `sam` in `?ref=sam`.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Two-letter ISO country code where the click originated.
    
</dd>
</dl>

<dl>
<dd>

**device:** `typing.Optional[str]` — Device type, e.g. `desktop`, `mobile` or `tablet`.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[str]` — URL of the page the visitor landed on.
    
</dd>
</dl>

<dl>
<dd>

**referrer:** `typing.Optional[str]` — URL of the referring page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.clicks.<a href="src/tolt/clicks/client.py">get</a>(...) -> GetClickResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a recorded click by ID, with the partner, link, page, referrer, country, device and browser it came from.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.clicks.get(
    id="clk_mEsbFYv6ZjqXjAoFwokjS6v6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Partners
<details><summary><code>client.partners.<a href="src/tolt/partners/client.py">bulk_approve</a>(...) -> BulkApprovePartnersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Approves up to 100 partners. Each id is processed on its own and the response reports the outcome per id, so one refused partner does not fail the request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partners.bulk_approve(
    ids=[
        "part_NLYzgNKuSuASvrvoxNtau6SY",
        "part_9fQ2xLLmN3kP8dRvT1wYbHcS"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.List[str]` — Ids of the partners to act on, as returned when listing partners. Each one succeeds or fails on its own and gets its own entry in results.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partners.<a href="src/tolt/partners/client.py">bulk_reject</a>(...) -> BulkRejectPartnersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Rejects up to 100 partners with an optional shared rejection note. Each id is processed on its own and the response reports the outcome per id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partners.bulk_reject(
    ids=[
        "part_NLYzgNKuSuASvrvoxNtau6SY",
        "part_9fQ2xLLmN3kP8dRvT1wYbHcS"
    ],
    rejection_note="Site does not match our audience.",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.List[str]` — Ids of the partners to act on, as returned when listing partners. Each one succeeds or fails on its own and gets its own entry in results.
    
</dd>
</dl>

<dl>
<dd>

**rejection_note:** `typing.Optional[str]` — Reason for the rejection, shown to the partner in the partner portal. Null clears an earlier note.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partners.<a href="src/tolt/partners/client.py">list</a>(...) -> ListPartnersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists onboarded partners. Filter by status, program, group or external_id, search by name, email or company, and page with cursors.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partners.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListPartnersRequestOrder]` — Ranking direction: desc puts the most recently created or updated rows first.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ListPartnersRequestSort]` — Timestamp to order and page by: created_at follows creation order, updated_at follows each item's most recent change.
    
</dd>
</dl>

<dl>
<dd>

**starting_after:** `typing.Optional[str]` — Continue after a position: the next_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**ending_before:** `typing.Optional[str]` — Page backward from a position: the prev_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Start of a window on when items were created: items created at this time or later are included, for example 2026-01-01T00:00:00Z. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — End of a window on when items were created: only items created before this time are included. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**updated_after:** `typing.Optional[datetime.datetime]` — Only items last changed at or after this moment; with sort=updated_at, use it to fetch what changed since a previous sync.
    
</dd>
</dl>

<dl>
<dd>

**updated_before:** `typing.Optional[datetime.datetime]` — Only items last changed before this moment; pair it with updated_after to fetch what changed in a period.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[ListPartnersRequestStatus]` — Keep only partners at this review stage; approved partners appear as active.
    
</dd>
</dl>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**group_id:** `typing.Optional[str]` — Limit to partners in one group, by the group id (grp_...) as returned when listing groups.
    
</dd>
</dl>

<dl>
<dd>

**tag_id:** `typing.Optional[str]` — Limit to partners with this tag, by the tag id (ptag_...) as returned when listing partner tags.
    
</dd>
</dl>

<dl>
<dd>

**external_id:** `typing.Optional[str]` — Keep only partners with this external_id, matched exactly. Add program_id to get at most one partner.
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Text matched anywhere in the partner's id, email, first name, last name or company name, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partners.<a href="src/tolt/partners/client.py">create</a>(...) -> CreatePartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an onboarded partner together with their referral link. The link value defaults to a slug of the partner's name or email and the parameter to the program's first link parameter. Omit group_id to place the partner in the program's default group.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment
from tolt.partners import CreatePartnerRequestLink

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partners.create(
    email="sam@example.com",
    program_id="prg_T6z8aRW3XCmvFWP972RKxpAd",
    external_id="user_123",
    first_name="Sam",
    last_name="Taylor",
    group_id="grp_zUQ8Pt281MsbNDApmDPN3Y2a",
    link=CreatePartnerRequestLink(
        value="sam",
        param="ref",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**email:** `str` — Partner's email address, where program emails such as the welcome email go. It identifies the partner in the program, so it cannot match another partner's email there, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**program_id:** `str` — Id of the program to add the partner to (prg_...), as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**external_id:** `typing.Optional[str]` — Your own id for this partner, such as the user id in your app, so you can find them by it later. No other partner in the program can have it.
    
</dd>
</dl>

<dl>
<dd>

**first_name:** `typing.Optional[str]` — Partner's first name. With last_name it is used for the default link value when link is omitted.
    
</dd>
</dl>

<dl>
<dd>

**last_name:** `typing.Optional[str]` — Partner's last name. With first_name it makes up the name shown for the partner unless display_name is set.
    
</dd>
</dl>

<dl>
<dd>

**display_name:** `typing.Optional[str]` — Overrides the name shown for the partner; defaults to the first and last name.
    
</dd>
</dl>

<dl>
<dd>

**company_name:** `typing.Optional[str]` — Business the partner promotes through, if they are a company rather than a person. Leave it out for an individual.
    
</dd>
</dl>

<dl>
<dd>

**country_code:** `typing.Optional[str]` — Two-letter ISO country code.
    
</dd>
</dl>

<dl>
<dd>

**website_url:** `typing.Optional[str]` — URL of the partner's website, starting with http:// or https://.
    
</dd>
</dl>

<dl>
<dd>

**created_at:** `typing.Optional[datetime.datetime]` — Backdate the partner's creation time. Defaults to now.
    
</dd>
</dl>

<dl>
<dd>

**group_id:** `typing.Optional[str]` — Group in the program. Defaults to the program's default group.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[CreatePartnerRequestStatus]` — Use pending to add the partner as an application that still needs approval instead of an active partner.
    
</dd>
</dl>

<dl>
<dd>

**link:** `typing.Optional[CreatePartnerRequestLink]` — The referral link created with the partner. Leave it out to build the slug from the partner's name, or from the part of the email before the @ when there is no name.
    
</dd>
</dl>

<dl>
<dd>

**notify_partner:** `typing.Optional[bool]` — Send the partner the program's welcome email. Only goes out when the program's welcome email is enabled and the partner is active.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partners.<a href="src/tolt/partners/client.py">get</a>(...) -> GetPartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a partner by ID, with their profile, status, group and program.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partners.get(
    id="part_NLYzgNKuSuASvrvoxNtau6SY",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partners.<a href="src/tolt/partners/client.py">update</a>(...) -> UpdatePartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Edits profile fields and group membership. Status changes go through the approve, reject and suspend actions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partners.update(
    id="part_NLYzgNKuSuASvrvoxNtau6SY",
    first_name="Sam",
    last_name="Taylor",
    group_id="grp_zUQ8Pt281MsbNDApmDPN3Y2a",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**first_name:** `typing.Optional[str]` — Partner's first name. Partners manage it from their account: a request that changes it returns 400, sending the current value is accepted.
    
</dd>
</dl>

<dl>
<dd>

**last_name:** `typing.Optional[str]` — Partner's family name. Partners manage it from their account: a request that changes it returns 400, sending the current value is accepted.
    
</dd>
</dl>

<dl>
<dd>

**company_name:** `typing.Optional[str]` — Business the partner promotes through. Partners manage it from their account: a request that changes it returns 400, sending the current value is accepted.
    
</dd>
</dl>

<dl>
<dd>

**country_code:** `typing.Optional[str]` — Partner's country as a two-letter ISO code. Partners manage it from their account: a request that changes it returns 400, sending the current value is accepted.
    
</dd>
</dl>

<dl>
<dd>

**website_url:** `typing.Optional[str]` — URL of the partner's website, starting with http:// or https://; null clears it.
    
</dd>
</dl>

<dl>
<dd>

**external_id:** `typing.Optional[str]` — Your own id for this partner, such as the user id in your app. No other partner in the program can have it; null clears it.
    
</dd>
</dl>

<dl>
<dd>

**group_id:** `typing.Optional[str]` — Id of a group in the partner's program to move them to (grp_...), as returned when listing groups. Commission flows scoped to that group then apply to them; null removes them from their group.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partners.<a href="src/tolt/partners/client.py">approve</a>(...) -> ApprovePartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Makes the partner active. A partner who was not already active is sent the program's approval email.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partners.approve(
    id="part_NLYzgNKuSuASvrvoxNtau6SY",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partners.<a href="src/tolt/partners/client.py">reject</a>(...) -> RejectPartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Rejects the partner. A partner who was not already rejected is sent the program's rejection email with the note.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partners.reject(
    id="part_NLYzgNKuSuASvrvoxNtau6SY",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**rejection_note:** `typing.Optional[str]` — Reason for the rejection, shown to the partner in the partner portal. Null clears an earlier note.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partners.<a href="src/tolt/partners/client.py">suspend</a>(...) -> SuspendPartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Suspends the partner, with an optional suspension_reason. Use the approve action to make them active again.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partners.suspend(
    id="part_NLYzgNKuSuASvrvoxNtau6SY",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**suspension_reason:** `typing.Optional[str]` — Reason for the suspension, shown to the partner in the partner portal. Null clears an earlier reason.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partners.<a href="src/tolt/partners/client.py">add_partner_tags</a>(...) -> AddPartnerTagsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Puts one or more tags on the partner. Each tag must belong to the partner's program; tags the partner already has stay as they are. Returns every tag the partner now has, and sends partner.updated if any tag was added.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partners.add_partner_tags(
    id="part_NLYzgNKuSuASvrvoxNtau6SY",
    tag_ids=[
        "ptag_zDEcdqNuNBPcokarWxBnk9gB"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**tag_ids:** `typing.List[str]` — Ids of the tags to add (ptag_...), as returned when listing partner tags. Each must belong to the partner's program. Tags the partner already has stay as they are.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partners.<a href="src/tolt/partners/client.py">remove_partner_tag</a>(...) -> RemovePartnerTagResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Takes the tag off the partner. Removing a tag the partner does not have succeeds and changes nothing. Returns every tag the partner still has, and sends partner.updated if the tag was removed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partners.remove_partner_tag(
    id="part_NLYzgNKuSuASvrvoxNtau6SY",
    tag_id="ptag_zDEcdqNuNBPcokarWxBnk9gB",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**tag_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## PartnerTags
<details><summary><code>client.partner_tags.<a href="src/tolt/partner_tags/client.py">list_partner_tags</a>(...) -> ListPartnerTagsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the tags you can put on partners. Filter by program, search by name, and page with cursors.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partner_tags.list_partner_tags()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListPartnerTagsRequestOrder]` — Ranking direction: desc puts the most recently created or updated rows first.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ListPartnerTagsRequestSort]` — Timestamp to order and page by: created_at follows creation order, updated_at follows each item's most recent change.
    
</dd>
</dl>

<dl>
<dd>

**starting_after:** `typing.Optional[str]` — Continue after a position: the next_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**ending_before:** `typing.Optional[str]` — Page backward from a position: the prev_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Start of a window on when items were created: items created at this time or later are included, for example 2026-01-01T00:00:00Z. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — End of a window on when items were created: only items created before this time are included. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**updated_after:** `typing.Optional[datetime.datetime]` — Only items last changed at or after this moment; with sort=updated_at, use it to fetch what changed since a previous sync.
    
</dd>
</dl>

<dl>
<dd>

**updated_before:** `typing.Optional[datetime.datetime]` — Only items last changed before this moment; pair it with updated_after to fetch what changed in a period.
    
</dd>
</dl>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Text matched anywhere in the tag name, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partner_tags.<a href="src/tolt/partner_tags/client.py">create_partner_tag</a>(...) -> CreatePartnerTagResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a tag in a program. Put it on partners with POST /v2/partners/{id}/tags.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partner_tags.create_partner_tag(
    program_id="prg_T6z8aRW3XCmvFWP972RKxpAd",
    name="VIP",
    color="#2457D6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**program_id:** `str` — Id of the program the tag belongs to (prg_...), as returned when listing programs. Only partners in that program can have the tag.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — Label shown on the partner in the dashboard, up to 50 characters. A program cannot have two tags with the same name, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**color:** `typing.Optional[str]` — Color of the tag in the dashboard, as a hex code like #2457D6. Defaults to one of the dashboard's tag colors.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partner_tags.<a href="src/tolt/partner_tags/client.py">get_partner_tag</a>(...) -> GetPartnerTagResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a partner tag by ID, with how many partners have it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partner_tags.get_partner_tag(
    id="ptag_zDEcdqNuNBPcokarWxBnk9gB",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partner_tags.<a href="src/tolt/partner_tags/client.py">update_partner_tag</a>(...) -> UpdatePartnerTagResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Renames a tag or changes its color. Partners who have the tag keep it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partner_tags.update_partner_tag(
    id="ptag_zDEcdqNuNBPcokarWxBnk9gB",
    name="VIP",
    color="#2457D6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Label shown on the partner in the dashboard, up to 50 characters. A program cannot have two tags with the same name, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**color:** `typing.Optional[str]` — Color of the tag in the dashboard, as a hex code like #2457D6.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partner_tags.<a href="src/tolt/partner_tags/client.py">delete_partner_tag</a>(...) -> DeletePartnerTagResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a tag and removes it from every partner who has it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.partner_tags.delete_partner_tag(
    id="ptag_zDEcdqNuNBPcokarWxBnk9gB",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Programs
<details><summary><code>client.programs.<a href="src/tolt/programs/client.py">list</a>(...) -> ListProgramsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the programs in your organization, with search, date filters and cursor pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.programs.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListProgramsRequestOrder]` — Ranking direction: desc puts the most recently created or updated rows first.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ListProgramsRequestSort]` — Timestamp to order and page by: created_at follows creation order, updated_at follows each item's most recent change.
    
</dd>
</dl>

<dl>
<dd>

**starting_after:** `typing.Optional[str]` — Continue after a position: the next_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**ending_before:** `typing.Optional[str]` — Page backward from a position: the prev_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Start of a window on when items were created: items created at this time or later are included, for example 2026-01-01T00:00:00Z. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — End of a window on when items were created: only items created before this time are included. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**updated_after:** `typing.Optional[datetime.datetime]` — Only items last changed at or after this moment; with sort=updated_at, use it to fetch what changed since a previous sync.
    
</dd>
</dl>

<dl>
<dd>

**updated_before:** `typing.Optional[datetime.datetime]` — Only items last changed before this moment; pair it with updated_after to fetch what changed in a period.
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Text matched anywhere in the program name, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.programs.<a href="src/tolt/programs/client.py">get</a>(...) -> GetProgramResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a program by ID, with its name, currency, website, cookie duration and payout terms.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.programs.get(
    id="prg_T6z8aRW3XCmvFWP972RKxpAd",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customers
<details><summary><code>client.customers.<a href="src/tolt/customers/client.py">list</a>(...) -> ListCustomersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists customers. Filter by program, partner, link, click, status or your own customer_id, and page with cursors.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.customers.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListCustomersRequestOrder]` — Ranking direction: desc puts the most recently created or updated rows first.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ListCustomersRequestSort]` — Timestamp to order and page by: created_at follows creation order, updated_at follows each item's most recent change.
    
</dd>
</dl>

<dl>
<dd>

**starting_after:** `typing.Optional[str]` — Continue after a position: the next_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**ending_before:** `typing.Optional[str]` — Page backward from a position: the prev_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Start of a window on when items were created: items created at this time or later are included, for example 2026-01-01T00:00:00Z. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — End of a window on when items were created: only items created before this time are included. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**updated_after:** `typing.Optional[datetime.datetime]` — Only items last changed at or after this moment; with sort=updated_at, use it to fetch what changed since a previous sync.
    
</dd>
</dl>

<dl>
<dd>

**updated_before:** `typing.Optional[datetime.datetime]` — Only items last changed before this moment; pair it with updated_after to fetch what changed in a period.
    
</dd>
</dl>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**partner_id:** `typing.Optional[str]` — Limit to one partner, by its id (part_...) as returned when listing partners.
    
</dd>
</dl>

<dl>
<dd>

**customer_id:** `typing.Optional[str]` — Exact match on the customer's customer_id field, the id the customer has in your own system or billing provider; not the Tolt customer id.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[ListCustomersRequestStatus]` — Keep only customers at this lifecycle stage, from signed-up leads through trials to paying, canceled or suspended customers. Leave it out to include every stage.
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Text matched anywhere in the customer's email, name, identifier or customer_id, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**click_id:** `typing.Optional[str]` — Only the customers attributed to this click, by its id (clk_...).
    
</dd>
</dl>

<dl>
<dd>

**link_id:** `typing.Optional[str]` — Only customers attributed to this referral link (lnk_...), directly or through one of its clicks.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customers.<a href="src/tolt/customers/client.py">create</a>(...) -> CreateCustomerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a customer attributed to a partner. Pass partner_id or link_id, and optionally the click_id that brought them in.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.customers.create(
    email="alex@example.com",
    name="Alex Morgan",
    customer_id="user_4821",
    link_id="lnk_mtTeeckFa1vMdvDFXretQNs6",
    partner_id="part_NLYzgNKuSuASvrvoxNtau6SY",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**email:** `typing.Optional[str]` — Customer's email, stored lowercased and used as their identifier. It must not belong to another customer. Provide this or customer_id.
    
</dd>
</dl>

<dl>
<dd>

**promotion_code:** `typing.Optional[str]` — Resolve a code in the partner’s program, ignoring case, preferring partner, group, then program scope. An unmatched code leaves attribution unchanged.
    
</dd>
</dl>

<dl>
<dd>

**created_at:** `typing.Optional[datetime.datetime]` — When the customer was created, for backdating. Defaults to now; lead_at, and active_at for active customers, default to it.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Customer's full name as you want it shown in the dashboard; it does not affect attribution or matching.
    
</dd>
</dl>

<dl>
<dd>

**customer_id:** `typing.Optional[str]` — Customer's id in your billing system, such as a Stripe customer id. The billing integration matches payments to this customer by it. Provide this or email.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[CreateCustomerRequestStatus]` — Lifecycle stage of the customer. Defaults to lead (signed up, not paying yet); recording a transaction for the customer makes them active.
    
</dd>
</dl>

<dl>
<dd>

**subscription_id:** `typing.Optional[str]` — Customer's subscription id in your billing system, such as a Stripe subscription id.
    
</dd>
</dl>

<dl>
<dd>

**click_id:** `typing.Optional[str]` — Id of the tracked click the customer came from, as returned when listing clicks. It must belong to the partner, and its link is used when link_id is omitted.
    
</dd>
</dl>

<dl>
<dd>

**link_id:** `typing.Optional[str]` — Id of the referral link the customer came through (lnk_...). Without partner_id the link's partner is used; with it, the link must belong to that partner.
    
</dd>
</dl>

<dl>
<dd>

**partner_id:** `typing.Optional[str]` — Id of the partner who referred the customer (part_...), as returned when listing partners. The customer joins that partner's program. Provide this or link_id.
    
</dd>
</dl>

<dl>
<dd>

**lead_at:** `typing.Optional[datetime.datetime]` — When the customer signed up as a lead, as a timestamp with a time zone, for example 2026-03-01T12:00:00Z. Defaults to created_at.
    
</dd>
</dl>

<dl>
<dd>

**active_at:** `typing.Optional[datetime.datetime]` — When the customer became a paying customer, as a timestamp with a time zone. Defaults to created_at when status is active, otherwise it is set when a transaction is recorded for the customer.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customers.<a href="src/tolt/customers/client.py">get</a>(...) -> GetCustomerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a customer by ID, with its status, the partner it is attributed to and your own customer and subscription IDs.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.customers.get(
    id="cus_LBfjvtfct9pVUeLojMHiGnXv",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customers.<a href="src/tolt/customers/client.py">update</a>(...) -> UpdateCustomerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a customer's name, email, status, your own IDs, or the click and link the customer came from.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.customers.update(
    id="cus_LBfjvtfct9pVUeLojMHiGnXv",
    name="Alex Morgan",
    status="active",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**email:** `typing.Optional[str]` — New email, stored lowercased and used as the customer's identifier. It must not belong to another customer.
    
</dd>
</dl>

<dl>
<dd>

**promotion_code:** `typing.Optional[str]` — Resolve a code in the partner’s program, ignoring case, preferring partner, group, then program scope. An unmatched code leaves attribution unchanged. Null clears the promotion code and its derived attribution.
    
</dd>
</dl>

<dl>
<dd>

**created_at:** `typing.Optional[datetime.datetime]` — When the customer was created, as a timestamp with a time zone, for example 2026-03-01T12:00:00Z. Reports and filters that date customers by creation use it; those that date them by conversion read active_at, which this does not change.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Customer's full name as you want it shown in the dashboard; it does not affect attribution or matching.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[UpdateCustomerRequestStatus]` — Lifecycle stage of the customer. Changing it does not set active_at or run commission flows.
    
</dd>
</dl>

<dl>
<dd>

**customer_id:** `typing.Optional[str]` — Customer's id in your billing system, such as a Stripe customer id. The billing integration matches payments to this customer by it.
    
</dd>
</dl>

<dl>
<dd>

**subscription_id:** `typing.Optional[str]` — Customer's subscription id in your billing system, such as a Stripe subscription id.
    
</dd>
</dl>

<dl>
<dd>

**click_id:** `typing.Optional[str]` — Id of the tracked click the customer came from, as returned when listing clicks. It must belong to the customer's partner; link_id is not changed.
    
</dd>
</dl>

<dl>
<dd>

**link_id:** `typing.Optional[str]` — Id of the referral link the customer came through (lnk_...). It must belong to the customer's partner; a customer without a partner takes the link's partner and program.
    
</dd>
</dl>

<dl>
<dd>

**lead_at:** `typing.Optional[datetime.datetime]` — When the customer signed up as a lead, as a timestamp with a time zone, for example 2026-03-01T12:00:00Z.
    
</dd>
</dl>

<dl>
<dd>

**active_at:** `typing.Optional[datetime.datetime]` — When the customer became a paying customer, as a timestamp with a time zone.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customers.<a href="src/tolt/customers/client.py">delete</a>(...) -> DeleteCustomerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a customer. Fails when any of the customer's commissions is paid or already included in a payout.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.customers.delete(
    id="cus_LBfjvtfct9pVUeLojMHiGnXv",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Commissions
<details><summary><code>client.commissions.<a href="src/tolt/commissions/client.py">bulk_approve</a>(...) -> BulkApproveCommissionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Approves up to 100 commissions and reports the outcome per id. Successful changes and affected draft invoice totals commit together.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.commissions.bulk_approve(
    ids=[
        "comm_X85RLnefjTCNrypH4MA1PdSp",
        "comm_3RtV9kQ2mW8nX5pL1sB7cD4f"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.List[str]` — Ids of the commissions to act on, as returned when listing commissions. Each one succeeds or fails on its own and gets its own entry in results.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commissions.<a href="src/tolt/commissions/client.py">bulk_decline</a>(...) -> BulkDeclineCommissionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Declines up to 100 commissions and reports the outcome per id. Successful changes and affected draft invoice totals commit together.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.commissions.bulk_decline(
    ids=[
        "comm_X85RLnefjTCNrypH4MA1PdSp",
        "comm_3RtV9kQ2mW8nX5pL1sB7cD4f"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.List[str]` — Ids of the commissions to act on, as returned when listing commissions. Each one succeeds or fails on its own and gets its own entry in results.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commissions.<a href="src/tolt/commissions/client.py">list</a>(...) -> ListCommissionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists commissions. Filter by program, partner, customer, transaction, status or type, and page with cursors.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.commissions.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListCommissionsRequestOrder]` — Ranking direction: desc puts the most recently created or updated rows first.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ListCommissionsRequestSort]` — Timestamp to order and page by: created_at follows creation order, updated_at follows each item's most recent change.
    
</dd>
</dl>

<dl>
<dd>

**starting_after:** `typing.Optional[str]` — Continue after a position: the next_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**ending_before:** `typing.Optional[str]` — Page backward from a position: the prev_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Start of a window on when items were created: items created at this time or later are included, for example 2026-01-01T00:00:00Z. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — End of a window on when items were created: only items created before this time are included. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**updated_after:** `typing.Optional[datetime.datetime]` — Only items last changed at or after this moment; with sort=updated_at, use it to fetch what changed since a previous sync.
    
</dd>
</dl>

<dl>
<dd>

**updated_before:** `typing.Optional[datetime.datetime]` — Only items last changed before this moment; pair it with updated_after to fetch what changed in a period.
    
</dd>
</dl>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**partner_id:** `typing.Optional[str]` — Limit to one partner, by its id (part_...) as returned when listing partners.
    
</dd>
</dl>

<dl>
<dd>

**customer_id:** `typing.Optional[str]` — Only commissions for this customer, by Tolt customer id (cus_...) as returned when listing customers.
    
</dd>
</dl>

<dl>
<dd>

**transaction_id:** `typing.Optional[str]` — Only commissions linked to this transaction, by its id (txn_...).
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[str]` — Only commissions in this status, matched exactly, such as pending, approved or paid.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[str]` — Only commissions whose type equals this stored value exactly.
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Text matched anywhere in the commission id or its charge_id, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commissions.<a href="src/tolt/commissions/client.py">create</a>(...) -> CreateCommissionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Supports historical created_at values. Status defaults to approved when omitted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.commissions.create(
    amount=1000,
    customer_id="cus_LBfjvtfct9pVUeLojMHiGnXv",
    revenue=5000,
    status="approved",
    source="api",
    transaction_id="txn_fB3egT1sKNVNu3ZYuU1ypYDA",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**amount:** `int` — What the partner earns for this commission, in minor units of the program currency (cents for USD).
    
</dd>
</dl>

<dl>
<dd>

**created_at:** `typing.Optional[datetime.datetime]` — When the commission was earned, as a timestamp with a time zone, for example 2026-03-01T12:00:00Z. Reports and filters by creation date place the commission on this date; the upcoming approvals forecast goes by its scheduled approval date, which this does not change. Defaults to now.
    
</dd>
</dl>

<dl>
<dd>

**customer_id:** `typing.Optional[str]` — Id of the customer the commission is for (cus_...), as returned when listing customers. The commission goes to the customer's partner and program; partner_id and program_id can be left out, and when given they must match the customer's.
    
</dd>
</dl>

<dl>
<dd>

**partner_id:** `typing.Optional[str]` — Id of the partner who earns the commission (part_...), as returned when listing partners. Used with program_id when no customer_id is given.
    
</dd>
</dl>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Id of the partner's program (prg_...). Required with partner_id when no customer_id is given.
    
</dd>
</dl>

<dl>
<dd>

**revenue:** `typing.Optional[int]` — The sale amount the commission is based on, in minor units of the program currency.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[CreateCommissionRequestStatus]` 
    
</dd>
</dl>

<dl>
<dd>

**source:** `typing.Optional[str]` — Free-form label for where the commission came from, such as stripe or api.
    
</dd>
</dl>

<dl>
<dd>

**charge_id:** `typing.Optional[str]` — Id of the payment in your billing system that the commission is for, such as a Stripe charge id.
    
</dd>
</dl>

<dl>
<dd>

**transaction_id:** `typing.Optional[str]` — Id of the transaction the commission is for (txn_...). It must belong to the commission's customer, or to its partner and program, and must not be refunded.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commissions.<a href="src/tolt/commissions/client.py">get</a>(...) -> GetCommissionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a commission by ID, with its amount, status, type and partner, plus its customer and transaction when it has them.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.commissions.get(
    id="comm_X85RLnefjTCNrypH4MA1PdSp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commissions.<a href="src/tolt/commissions/client.py">update</a>(...) -> UpdateCommissionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Unpaid commissions can be changed unless linked to a confirmed invoice or legacy autopayout invoice. Affected draft invoice totals are recalculated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.commissions.update(
    id="comm_X85RLnefjTCNrypH4MA1PdSp",
    amount=1000,
    revenue=5000,
    status="approved",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**amount:** `typing.Optional[int]` — What the partner earns for this commission, in minor units of the program currency (cents for USD).
    
</dd>
</dl>

<dl>
<dd>

**revenue:** `typing.Optional[int]` — The sale amount the commission is based on, in minor units of the program currency.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[UpdateCommissionRequestStatus]` 
    
</dd>
</dl>

<dl>
<dd>

**source:** `typing.Optional[str]` — Free-form label for where the commission came from, such as stripe or api.
    
</dd>
</dl>

<dl>
<dd>

**charge_id:** `typing.Optional[str]` — Id of the payment in your billing system that the commission is for, such as a Stripe charge id.
    
</dd>
</dl>

<dl>
<dd>

**transaction_id:** `typing.Optional[str]` — Id of the transaction the commission is for (txn_...). It must belong to the commission's customer, or to its partner and program, and must not be refunded.
    
</dd>
</dl>

<dl>
<dd>

**created_at:** `typing.Optional[datetime.datetime]` — When the commission was earned, as a timestamp with a time zone, for example 2026-03-01T12:00:00Z. Reports and filters by creation date place the commission on this date; the upcoming approvals forecast goes by its scheduled approval date, which this does not change.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commissions.<a href="src/tolt/commissions/client.py">delete</a>(...) -> DeleteCommissionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a commission. Fails for paid commissions, refund commissions, commissions on a refunded transaction, and those on a confirmed or legacy autopayout invoice.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.commissions.delete(
    id="comm_X85RLnefjTCNrypH4MA1PdSp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commissions.<a href="src/tolt/commissions/client.py">approve</a>(...) -> ApproveCommissionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks a commission approved so it is included in the next payout. Fails for paid commissions, refund commissions, commissions on a refunded transaction, and those on a confirmed or legacy autopayout invoice.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.commissions.approve(
    id="comm_X85RLnefjTCNrypH4MA1PdSp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.commissions.<a href="src/tolt/commissions/client.py">decline</a>(...) -> DeclineCommissionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks a commission declined so it is left out of payouts until it is approved again. Fails for paid commissions, refund commissions, commissions on a refunded transaction, and those on a confirmed or legacy autopayout invoice.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.commissions.decline(
    id="comm_X85RLnefjTCNrypH4MA1PdSp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Payouts
<details><summary><code>client.payouts.<a href="src/tolt/payouts/client.py">bulk_mark_payouts_as_paid</a>(...) -> BulkMarkPayoutsAsPaidResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks up to 100 payouts as paid and reports the outcome per id, with the same rules as marking one payout as paid. Successful changes commit together.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.payouts.bulk_mark_payouts_as_paid(
    ids=[
        "pout_Hq4XcN8rTb2VmK7sWp3LdYf9",
        "pout_6TzR2kWq9NcB4vXm8JpLs3Dh"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.List[str]` — Ids of the payouts to act on, as returned when listing payouts. Each one succeeds or fails on its own and gets its own entry in results.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.payouts.<a href="src/tolt/payouts/client.py">list_payouts</a>(...) -> ListPayoutsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists payouts with what each one owes its partner. Filter by program, partner, status, period, invoice or paid date, and page with cursors. Use status=pending to find the payouts left to pay.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.payouts.list_payouts()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListPayoutsRequestOrder]` — Ranking direction: desc puts the most recently created or updated rows first.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ListPayoutsRequestSort]` — Timestamp to order and page by: created_at follows creation order, updated_at follows each item's most recent change.
    
</dd>
</dl>

<dl>
<dd>

**starting_after:** `typing.Optional[str]` — Continue after a position: the next_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**ending_before:** `typing.Optional[str]` — Page backward from a position: the prev_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Start of a window on when items were created: items created at this time or later are included, for example 2026-01-01T00:00:00Z. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — End of a window on when items were created: only items created before this time are included. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**updated_after:** `typing.Optional[datetime.datetime]` — Only items last changed at or after this moment; with sort=updated_at, use it to fetch what changed since a previous sync.
    
</dd>
</dl>

<dl>
<dd>

**updated_before:** `typing.Optional[datetime.datetime]` — Only items last changed before this moment; pair it with updated_after to fetch what changed in a period.
    
</dd>
</dl>

<dl>
<dd>

**partner_id:** `typing.Optional[str]` — Limit to one partner, by its id (part_...) as returned when listing partners.
    
</dd>
</dl>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[str]` — Only payouts in this status, matched exactly against the stored value, such as paid.
    
</dd>
</dl>

<dl>
<dd>

**period:** `typing.Optional[str]` — Commission period a payout covers, written as start and end dates like 2026-08-01 - 2026-08-31 and matched exactly; read it from a payout first.
    
</dd>
</dl>

<dl>
<dd>

**invoice_id:** `typing.Optional[str]` — Only payouts on this invoice, by its id (inv_...) as shown in a payout's invoice_id.
    
</dd>
</dl>

<dl>
<dd>

**paid_after:** `typing.Optional[datetime.datetime]` — Start of a window on when payouts were paid: only payouts paid at this time or later, for example 2026-01-01T00:00:00Z. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**paid_before:** `typing.Optional[datetime.datetime]` — End of a window on when payouts were paid: only payouts paid before this time. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.payouts.<a href="src/tolt/payouts/client.py">get_payout</a>(...) -> GetPayoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a payout by ID, with its status, period, amount and the partner and program it belongs to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.payouts.get_payout(
    id="pout_Hq4XcN8rTb2VmK7sWp3LdYf9",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.payouts.<a href="src/tolt/payouts/client.py">delete_payout</a>(...) -> DeletePayoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a pending payout that is not on an invoice. Its commissions are taken off it and stay approved, so a later payout can include them.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.payouts.delete_payout(
    id="pout_Hq4XcN8rTb2VmK7sWp3LdYf9",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.payouts.<a href="src/tolt/payouts/client.py">mark_payout_as_paid</a>(...) -> MarkPayoutAsPaidResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records that you paid the partner yourself. The payout's approved commissions become paid and each one sends commission.updated, commissions in any other status are taken off the payout, and the partner gets the payout paid email when it is on for the program and the partner. Works on pending and failed payouts, and fails while the payout is on an unpaid invoice. A payout that is already paid is returned unchanged.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.payouts.mark_payout_as_paid(
    id="pout_Hq4XcN8rTb2VmK7sWp3LdYf9",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Transactions
<details><summary><code>client.transactions.<a href="src/tolt/transactions/client.py">list</a>(...) -> ListTransactionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists transactions. Filter by program, partner, customer or status, and page with cursors.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.transactions.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListTransactionsRequestOrder]` — Ranking direction: desc puts the most recently created or updated rows first.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ListTransactionsRequestSort]` — Timestamp to order and page by: created_at follows creation order, updated_at follows each item's most recent change.
    
</dd>
</dl>

<dl>
<dd>

**starting_after:** `typing.Optional[str]` — Continue after a position: the next_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**ending_before:** `typing.Optional[str]` — Page backward from a position: the prev_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Start of a window on when items were created: items created at this time or later are included, for example 2026-01-01T00:00:00Z. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — End of a window on when items were created: only items created before this time are included. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**updated_after:** `typing.Optional[datetime.datetime]` — Only items last changed at or after this moment; with sort=updated_at, use it to fetch what changed since a previous sync.
    
</dd>
</dl>

<dl>
<dd>

**updated_before:** `typing.Optional[datetime.datetime]` — Only items last changed before this moment; pair it with updated_after to fetch what changed in a period.
    
</dd>
</dl>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**partner_id:** `typing.Optional[str]` — Limit to one partner, by its id (part_...) as returned when listing partners.
    
</dd>
</dl>

<dl>
<dd>

**customer_id:** `typing.Optional[str]` — Only transactions from this customer, by Tolt customer id (cus_...) as returned when listing customers.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[str]` — Only transactions in this status, matched exactly, such as paid or refunded.
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Text matched anywhere in the transaction id or its charge_id, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.<a href="src/tolt/transactions/client.py">create</a>(...) -> CreateTransactionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Supports historical created_at values. product_id and product_name are stored and returned in product_ids and product_names arrays.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.transactions.create(
    product_id="prod_pro",
    product_name="Pro plan",
    amount=5000,
    customer_id="cus_LBfjvtfct9pVUeLojMHiGnXv",
    billing_type="subscription",
    interval="month",
    source="api",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**amount:** `int` — The payment amount in the smallest unit of the program currency (cents for USD); percentage commissions are calculated from it. It must be 0 or more: to reverse a payment, refund its transaction instead of recording a negative amount.
    
</dd>
</dl>

<dl>
<dd>

**customer_id:** `str` — Id of the customer who paid (cus_...), as returned when listing customers. The transaction goes to that customer's partner and program, and the customer becomes active.
    
</dd>
</dl>

<dl>
<dd>

**created_at:** `typing.Optional[datetime.datetime]` — When the payment happened, as a timestamp with a time zone, for example 2026-03-01T12:00:00Z. Reports and date filters place the transaction on this date. Defaults to now.
    
</dd>
</dl>

<dl>
<dd>

**product_id:** `typing.Optional[str]` — Id of the purchased product in your billing system. Commission flows can match on it.
    
</dd>
</dl>

<dl>
<dd>

**product_name:** `typing.Optional[str]` — Readable name of the purchased product, such as Pro plan. It is saved as the transaction's product name, which revenue_by_product groups revenue by; flows match on product_id, not on this name.
    
</dd>
</dl>

<dl>
<dd>

**billing_type:** `typing.Optional[str]` — Kind of payment: subscription for a recurring payment, or one_time. Commission flows can match on it.
    
</dd>
</dl>

<dl>
<dd>

**charge_id:** `typing.Optional[str]` — Id of the payment in your billing system, such as a Stripe charge id. A customer can have only one transaction per charge_id, so retrying a create with the same value returns 409 instead of booking the payment twice. An empty or whitespace-only charge_id is stored as no charge id and is not checked; any other value is stored and compared exactly as sent.
    
</dd>
</dl>

<dl>
<dd>

**click_id:** `typing.Optional[str]` — Id of the tracked click behind this payment, as returned when listing clicks. Commission flows use its link before falling back to the customer's link.
    
</dd>
</dl>

<dl>
<dd>

**interval:** `typing.Optional[str]` — Billing period of a subscription payment: month or year. Commission flows can match on it. Flows can also split a yearly payment into monthly commissions.
    
</dd>
</dl>

<dl>
<dd>

**source:** `typing.Optional[str]` — Where the transaction came from, such as stripe or api. Commissions that flows create from it copy this value.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.<a href="src/tolt/transactions/client.py">get</a>(...) -> GetTransactionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a transaction by ID, with its amount, status, billing details, products and the customer it belongs to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.transactions.get(
    id="txn_fB3egT1sKNVNu3ZYuU1ypYDA",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.<a href="src/tolt/transactions/client.py">update</a>(...) -> UpdateTransactionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a transaction's amount, status, billing or product details. Refunded transactions cannot be modified.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.transactions.update(
    id="txn_fB3egT1sKNVNu3ZYuU1ypYDA",
    amount=5000,
    product_name="Pro plan",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**amount:** `typing.Optional[int]` — The payment amount in the smallest unit of the program currency (cents for USD); percentage commissions are calculated from it.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[str]` — Payment status text, such as paid, which is what new transactions get. refunded is not accepted here: refund a transaction with the refund action. null clears the status.
    
</dd>
</dl>

<dl>
<dd>

**source:** `typing.Optional[str]` — Where the transaction came from, such as stripe or api.
    
</dd>
</dl>

<dl>
<dd>

**billing_type:** `typing.Optional[str]` — Kind of payment: subscription for a recurring payment, or one_time.
    
</dd>
</dl>

<dl>
<dd>

**charge_id:** `typing.Optional[str]` — Id of the payment in your billing system, such as a Stripe charge id.
    
</dd>
</dl>

<dl>
<dd>

**click_id:** `typing.Optional[str]` — Id of the tracked click behind this payment, as returned when listing clicks.
    
</dd>
</dl>

<dl>
<dd>

**product_id:** `typing.Optional[str]` — Id of the purchased product in your billing system.
    
</dd>
</dl>

<dl>
<dd>

**product_name:** `typing.Optional[str]` — Readable name of the purchased product, such as Pro plan. It is saved as the transaction's product name, which revenue_by_product groups revenue by; flows match on product_id, not on this name. null clears it.
    
</dd>
</dl>

<dl>
<dd>

**interval:** `typing.Optional[str]` — Billing period of a subscription payment: month or year.
    
</dd>
</dl>

<dl>
<dd>

**created_at:** `typing.Optional[datetime.datetime]` — When the payment happened, as a timestamp with a time zone, for example 2026-03-01T12:00:00Z. Reports and date filters place the transaction on this date.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.<a href="src/tolt/transactions/client.py">delete</a>(...) -> DeleteTransactionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a transaction. Refunded transactions and transactions that already have commissions cannot be deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.transactions.delete(
    id="txn_fB3egT1sKNVNu3ZYuU1ypYDA",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.<a href="src/tolt/transactions/client.py">refund</a>(...) -> RefundTransactionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Unpaid commissions are zeroed while preserving their original deducted commission amount, and affected draft invoices are recalculated. Paid commissions and commissions linked to legacy autopayout invoices receive a negative reversal.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.transactions.refund(
    id="txn_fB3egT1sKNVNu3ZYuU1ypYDA",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.<a href="src/tolt/transactions/client.py">rerun_flows</a>(...) -> RerunTransactionFlowsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Re-queues the transaction for asynchronous flow processing. Only transactions without an existing commission are eligible, so a rerun cannot create a duplicate commission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.transactions.rerun_flows(
    id="txn_fB3egT1sKNVNu3ZYuU1ypYDA",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Links
<details><summary><code>client.links.<a href="src/tolt/links/client.py">list</a>(...) -> ListLinksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists ordinary links. Campaign-managed links are excluded.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.links.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListLinksRequestOrder]` — Ranking direction: desc puts the most recently created or updated rows first.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ListLinksRequestSort]` — Timestamp to order and page by: created_at follows creation order, updated_at follows each item's most recent change.
    
</dd>
</dl>

<dl>
<dd>

**starting_after:** `typing.Optional[str]` — Continue after a position: the next_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**ending_before:** `typing.Optional[str]` — Page backward from a position: the prev_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Start of a window on when items were created: items created at this time or later are included, for example 2026-01-01T00:00:00Z. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — End of a window on when items were created: only items created before this time are included. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**updated_after:** `typing.Optional[datetime.datetime]` — Only items last changed at or after this moment; with sort=updated_at, use it to fetch what changed since a previous sync.
    
</dd>
</dl>

<dl>
<dd>

**updated_before:** `typing.Optional[datetime.datetime]` — Only items last changed before this moment; pair it with updated_after to fetch what changed in a period.
    
</dd>
</dl>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**partner_id:** `typing.Optional[str]` — Limit to one partner, by its id (part_...) as returned when listing partners.
    
</dd>
</dl>

<dl>
<dd>

**param:** `typing.Optional[str]` — Only links using this URL parameter name exactly, such as `ref` in `?ref=sam`.
    
</dd>
</dl>

<dl>
<dd>

**value:** `typing.Optional[str]` — Only links with this exact slug, such as `sam` in `?ref=sam`.
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Text matched anywhere in the link's slug (value) or parameter name, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.links.<a href="src/tolt/links/client.py">create</a>(...) -> CreateLinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a referral link for a partner. The value must be unique for its parameter, and param defaults to the program's.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.links.create(
    value="sam",
    param="ref",
    partner_id="part_NLYzgNKuSuASvrvoxNtau6SY",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**value:** `str` — Slug that identifies the partner in referral URLs, such as `sam` in `?ref=sam`, saved in lowercase. Pick one that no other link uses with the same parameter; a taken slug returns an error.
    
</dd>
</dl>

<dl>
<dd>

**partner_id:** `str` — Id of the partner who owns the link (part_...), as returned when listing partners. The link is created in that partner's program.
    
</dd>
</dl>

<dl>
<dd>

**param:** `typing.Optional[str]` — Query parameter of the link, e.g. `ref` in `?ref=sam`. Leave it out or send an empty string to use the program's first link parameter, which is what gets stored.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.links.<a href="src/tolt/links/client.py">get_by_param_value</a>(...) -> GetLinkByParamValueResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Looks up a single link by its parameter and value (value matched case-insensitively). Returns 404 when none matches.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.links.get_by_param_value(
    param="ref",
    value="sam",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**param:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**value:** `str` — Matched case-insensitively.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.links.<a href="src/tolt/links/client.py">get</a>(...) -> GetLinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets an ordinary or campaign-managed link by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.links.get(
    id="lnk_mtTeeckFa1vMdvDFXretQNs6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.links.<a href="src/tolt/links/client.py">update</a>(...) -> UpdateLinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an ordinary link. Its short links move to the new value. Campaign-managed links must be changed through campaigns.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.links.update(
    id="lnk_mtTeeckFa1vMdvDFXretQNs6",
    param="ref",
    value="sam",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**param:** `typing.Optional[str]` — New query parameter of the link, e.g. `ref` in `?ref=sam`. URLs with the old parameter stop matching this link.
    
</dd>
</dl>

<dl>
<dd>

**value:** `typing.Optional[str]` — New slug, e.g. `sam` in `?ref=sam`, stored lowercased. URLs using the old slug stop matching this link.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.links.<a href="src/tolt/links/client.py">delete</a>(...) -> DeleteLinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes an ordinary link and its short links, which stop working. Campaign-managed links must be changed through campaigns.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.links.delete(
    id="lnk_mtTeeckFa1vMdvDFXretQNs6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## PromotionCodes
<details><summary><code>client.promotion_codes.<a href="src/tolt/promotion_codes/client.py">list</a>(...) -> ListPromotionCodesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists promotion codes. Filter by program, partner or type, and page with cursors.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.promotion_codes.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListPromotionCodesRequestOrder]` — Ranking direction: desc puts the most recently created or updated rows first.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ListPromotionCodesRequestSort]` — Timestamp to order and page by: created_at follows creation order, updated_at follows each item's most recent change.
    
</dd>
</dl>

<dl>
<dd>

**starting_after:** `typing.Optional[str]` — Continue after a position: the next_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with ending_before.
    
</dd>
</dl>

<dl>
<dd>

**ending_before:** `typing.Optional[str]` — Page backward from a position: the prev_cursor of a previous page, or an item id when sorting by created_at. Cannot be combined with starting_after.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Start of a window on when items were created: items created at this time or later are included, for example 2026-01-01T00:00:00Z. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — End of a window on when items were created: only items created before this time are included. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**updated_after:** `typing.Optional[datetime.datetime]` — Only items last changed at or after this moment; with sort=updated_at, use it to fetch what changed since a previous sync.
    
</dd>
</dl>

<dl>
<dd>

**updated_before:** `typing.Optional[datetime.datetime]` — Only items last changed before this moment; pair it with updated_after to fetch what changed in a period.
    
</dd>
</dl>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**partner_id:** `typing.Optional[str]` — Limit to one partner, by its id (part_...) as returned when listing partners.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[ListPromotionCodesRequestType]` — Only codes giving this kind of discount: a fixed amount off or a percentage off.
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Text matched anywhere in the code, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.promotion_codes.<a href="src/tolt/promotion_codes/client.py">create</a>(...) -> CreatePromotionCodeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a promotion code for a partner, so customers who use it are credited to them. A partner cannot have the same code twice.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.promotion_codes.create(
    code="SAM20",
    type="percentage",
    value="20",
    partner_id="part_NLYzgNKuSuASvrvoxNtau6SY",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**code:** `str` — The discount code as customers enter it at checkout. Customers and payments that use it are attributed to the code's partner. A partner cannot have the same code twice, ignoring case. Recording it here does not create it in your billing system.
    
</dd>
</dl>

<dl>
<dd>

**partner_id:** `str` — Id of the partner the code belongs to (part_...), as returned when listing partners. The code is created in that partner's program.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[CreatePromotionCodeRequestType]` — Whether value is a percent off or a fixed amount off.
    
</dd>
</dl>

<dl>
<dd>

**value:** `typing.Optional[str]` — Size of the discount as a plain decimal: a percent from 0 to 100 for percentage codes ("20" is 20%), or an amount from 0 to 1,000,000 in major units of the program currency for fixed codes ("20" is 20.00).
    
</dd>
</dl>

<dl>
<dd>

**duration:** `typing.Optional[CreatePromotionCodesRequestDuration]` — How long a customer gets the discount: "one-time" for their first payment only, "repeating" for the number of months in duration_in_months, or "forever" for every payment. Recording it here does not change the code in your billing system. Defaults to "forever".
    
</dd>
</dl>

<dl>
<dd>

**duration_in_months:** `typing.Optional[int]` — How many monthly payments get the discount. Required when duration is "repeating", and only allowed then.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.promotion_codes.<a href="src/tolt/promotion_codes/client.py">get</a>(...) -> GetPromotionCodeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a promotion code by ID, with its discount type and value and the partner, group or program it belongs to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.promotion_codes.get(
    id="promo_gTCAUsWfdmN2GuCVRaHWNRan",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.promotion_codes.<a href="src/tolt/promotion_codes/client.py">update</a>(...) -> UpdatePromotionCodeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a promotion code's code, discount type or value.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.promotion_codes.update(
    id="promo_gTCAUsWfdmN2GuCVRaHWNRan",
    code="SAM20",
    type="percentage",
    value="20",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**code:** `typing.Optional[str]` — The discount code as customers enter it at checkout. Customers and payments that use it are attributed to the code's partner. A partner cannot have the same code twice, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[UpdatePromotionCodeRequestType]` — Whether value is a percent off or a fixed amount off.
    
</dd>
</dl>

<dl>
<dd>

**value:** `typing.Optional[str]` — Size of the discount as a plain decimal: a percent from 0 to 100 for percentage codes ("20" is 20%), or an amount from 0 to 1,000,000 in major units of the program currency for fixed codes ("20" is 20.00). null clears it.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.promotion_codes.<a href="src/tolt/promotion_codes/client.py">delete</a>(...) -> DeletePromotionCodeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a promotion code, so customers who use it afterwards are no longer attributed through it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.promotion_codes.delete(
    id="promo_gTCAUsWfdmN2GuCVRaHWNRan",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Reports
<details><summary><code>client.reports.<a href="src/tolt/reports/client.py">overview</a>(...) -> ReportsOverviewResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns revenue, commission, customer and partner totals for the organization or one program over a date range.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.reports.overview()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[datetime.date]` — Earliest day to include, by creation date. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.date]` — Latest day to include, by creation date; the whole day counts. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reports.<a href="src/tolt/reports/client.py">partners</a>(...) -> ReportsPartnersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one row of revenue, commissions, customers and clicks per partner over a date range, sorted and paged by offset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.reports.partners()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[datetime.date]` — Earliest day to include, by creation date (customers by the day they became active). Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.date]` — Latest day to include, by creation date (customers by the day they became active); the whole day counts. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[str]` — Only include transactions and commissions in this currency, such as USD; matching ignores case. Rows without their own currency use their program's.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — How many rows to skip before this page begins.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[PartnersReportsRequestSort]` — Metric to rank by, computed over the date window.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[PartnersReportsRequestOrder]` — Ranking direction: desc puts the highest values first.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reports.<a href="src/tolt/reports/client.py">links</a>(...) -> ReportsLinksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one row of revenue, commissions, customers and clicks per link over a date range, sorted and paged by offset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.reports.links()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[datetime.date]` — Earliest day to include, by creation date (customers by the day they became active). Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.date]` — Latest day to include, by creation date (customers by the day they became active); the whole day counts. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[str]` — Only include transactions and commissions in this currency, such as USD; matching ignores case. Rows without their own currency use their program's.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — How many rows to return in one page.
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — How many rows to skip before this page begins.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[LinksReportsRequestSort]` — Metric to rank by, computed over the date window.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[LinksReportsRequestOrder]` — Ranking direction: desc puts the highest values first.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reports.<a href="src/tolt/reports/client.py">timeseries</a>(...) -> ReportsTimeseriesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns revenue, commissions, customers and clicks per day, week or month over a date range, ready to chart.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.reports.timeseries()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[datetime.date]` — Earliest day to include, by creation date (customers by the day they became active). Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.date]` — Latest day to include, by creation date (customers by the day they became active); the whole day counts. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**granularity:** `typing.Optional[TimeseriesReportsRequestGranularity]` — Bucket size of the series; weeks start on Monday, months on the 1st, and each bucket is labeled with its first day.
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[str]` — Only include transactions and commissions in this currency, such as USD; matching ignores case. Rows without their own currency use their program's.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reports.<a href="src/tolt/reports/client.py">customers</a>(...) -> ReportsCustomersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns how many customers are in each subscription status for the organization or one program.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from tolt import ToltApi
from tolt.environment import ToltApiEnvironment

client = ToltApi(
    token="<token>",
    environment=ToltApiEnvironment.DEFAULT,
)

client.reports.customers()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**program_id:** `typing.Optional[str]` — Limit to one program, by its id (prg_...) as returned when listing programs.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[datetime.date]` — Earliest day to include, by the day customers became active. Leave it out for no lower bound.
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.date]` — Latest day to include, by the day customers became active; the whole day counts. Leave it out for no upper bound.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

