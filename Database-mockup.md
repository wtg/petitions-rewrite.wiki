![Database mockup](https://dl.boxcloud.com/api/2.0/internal_files/337990735004/versions/356830803404/representations/png_paged_2048x2048/content/1.png?access_token=1!MIjod6dV2wY228EsUuosRmnYubMyBtmoTtRGqFe9IdKqD-mECZgkeEoz7YzlwWsPVz58TRjlXcbVsnJh5pLTeLc-vcguZ5ffNrNfioawM6aJjjUrOBCpzHY0m0dI-Kuki-VxNYDUpkNSliAItL7FA4RsJ3b8zyqsvQ5utsdkgfQjVb2ldZ9FUvDk5eHv5rZGWzWJ_I7F2e-CtCla25NY8xo4OXMz9QmeD7JoND4WgTPrIB7GOUpWDc1dA2SCsvdIy68BwAqNQZi2ghT2KpkkxhUfv4-M_bhAN-ZM8vpswlxjocTrNp6EblHVAJORGwLbuxR96oAbUI0FFy8miLnWdufplyqewiZBHme24dXRtJD14uOaJg7rFoTpVb3i_iWam58gGsbzqRyi1_Zq29QAQuhyl-KUrpXSGurbgu_8cyf6Zy1zWeWH0Iu9oGx43XQW4LoIiygVrvlTbPMJH5oxhTTkbM8ZVG30AjGMjGhV87RXlIUHBUQPbAaPej2RO8Xza3ukTfYkH8QfZz597ftUhLx3x_XwpcBW_79mRWyS7lfotr1GEZg1gU0L8gECFjws8Q..&box_client_name=box-content-preview&box_client_version=1.55.0)

# Tables

## Users

_rcs\_id_: RPI RCS id, associated with RPI CAS, unique to user.

admin: 1 if user is site admin, 0 otherwise.

senate: 1 if user is in the student senate, 0 otherwise.

banned: 1 if user is banned from the site, 0 otherwise.

initials: Initials of the user, taken from the RCS id.

## Petitions

_petition\_id_: Unique to each petition.

title: Petition title.

description: The content of the petition.

created\_by: User who created the petition. Foreign key linked with rcs\_id from Users table.

committee_formed: 1 if a committee has been formed to respond to this petition, 0 otherwise.

response_date: The date the Senate responded to the petition.

tag\_1, tag\_2, tag\_3: Tags given to the petition. Foreign key linked with tag\_id from Tags table.

## Signatures

_signature\_id_: Unique to each signature. Technically not needed, but forced to be there by Django.

petition\_id: The petition signed by the user. Foreign key linked with petition\_id from Petitions table.

rcs\_id: The  user that signed the petition. Foreign key linked with rcs\_id from the Users table.

notifications\_on: 1 if the user has email notifications set to on for the given petition, 0 otherwise.

date\_signed: Date that the user signed the petition.

## Tags

_tag\_name_: Tag name.