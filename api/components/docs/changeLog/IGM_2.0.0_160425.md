## Change Log: IGM-2.0.0

<table>
<colgroup>
<col style="width: 63%" />
<col style="width: 36%" />
</colgroup>
<thead>
<tr class="header">
<th>Version</th>
<th>IGM_2.0.0_160425</th>
</tr>

<tr class="odd">
<th>Updates in API Specs on dev doc</th>
<th>16th April 2025</th>
</tr>
</thead>
<tbody>
</tbody>
</table>


**IGM-2.0.0**
  - Updated `images` structure with url & size_type
      ```
        "images": [
          {
            "url": "http://buyerapp.com/addtional-details/img1.png",
            "size_type": "xs"
          }
        ]
      ```
  - Added `message.issue.action.description.name` in attribute_ui.
  - Updated `media` structure with url
      ```
        "media": [
          {
            "url": "http://buyerapp.com/addtional-details/img1.png",
          }
        ]
      ```
  - Updated enums from actor_info to actors
  - Synced enums for actions and actors.
  - Updated, `updated_target` to `update_target`.
  - Added type `COUNTERPARTY_NP_GRO` in issue/on_issue calls for Illustrative Flow 1.

  ****22nd April 2025****
  - Changed description to descriptor in `actions` and `issues` to align with the core schema specification.

 ****2nd May 2025****
 - Added two new flows: `Illustrative Flow 4` & `Illustrative Flow 5 (TRV)`

 ****19th May 2025****
  - Updated resolver_ids in flows 1, 4, and 5

 ****30th Sep 2025****
  - Added TRACKING_ID, CBIL_CORRECTION & ENACH_CANCEL in resolution enums list
  - Added TRACKING_ID in refs enums list
  - Enabled Tags section
  - Synced Enums b/w swagger-UI & Enums section

 ****15th Dec 2026****
  - Added new error flow `Order ID Does Not Exist / Mismatched`
  