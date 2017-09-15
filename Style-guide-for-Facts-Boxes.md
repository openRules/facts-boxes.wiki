* [Template that demonstrates thus guide](http://openrules.github.io/template-facts-boxes-outline.html) ([edit](https://github.com/openRules/openRules.github.io/blob/master/template-facts-boxes-outline.html))
* This guide is based on principles at [Nielsen Norman Group](https://www.nngroup.com/articles/ten-usability-heuristics/) and [UTH-NCCD](https://sbmi.uth.edu/nccd/ehrusability/design/guidelines/Principles/)

## Consistency and standards:
* **Names of projects** should be front-loaded by starting with  the "P" from pico and be followed with "i". Abbreviations and synonyms should be appended within parentheses. Examples:
 * `Breast cancer screening with mammography`
 * `Cardiovascular disease prevention with statins`
 * `Prostate cancer screening with the prostate-specific antigen (PSA) test`
* **Versioning** is displayed at bottom of results. Example: `<div id="version" style="position: absolute; bottom:5px;color:gray; font-size:smaller;width:100%;text-align:center">Last updates: style 02/02/2020; content 1/1/2001. Click 'About' for recent changes.</div>`
* **Contact** is displayed at the bottom within about
* **Links**
 * External websites target an external window with an icon indicating this`<a href="http://pubmed.gov/26501536" title="Click to display source at PubMed in a new window" target="_blank" class="citation">ACS, 2015</a>&nbsp;<img src="https://raw.githubusercontent.com/openRules/openRules.github.io/master/images/External.svg.png" width="15" alt="opens in new window"/>` 
 * Local pages do not specify a target
* **Navigation**
 * Top nav menu: Top left is home icon/link ([rationale](https://www.nngroup.com/articles/centered-logos))
 * Bottom row: "For patients:<br/>what's next", Help make us better, About (version/), References

| For patients:<br/>What's next| Help us improve:<br/>Please collaborate | References | About | 
|:-------------:|:-------------:|:-----:|:-----:|
| Instructions to print result and take to health care provider | Instructions to contributing by using GitHub | Citations for the current rule |Links date of last update and to a wiki page that lists team member. Note that team page does not display contents without GitHub login. Includes Source code at GitHub; Manual for the R function; open issues; Authors |

## Recognition rather than recall
Names and labels:
* Sort order (topical or alphabetical)
* Front-loaded
* Familiar to all likely users (see picking best terminology below)
* Accurate
* Comprehensive yet concise
* Layering/revealing additional information (see linking to help below)
Details at https://www.nngroup.com/articles/recognition-and-recall/ 

## Match between system and the real world
For help with picking best terminology:
* To find what is most commonly used on the Internet
 * Compare counts of results at Google. For example, compare number of results for [acute renal failure](https://www.google.com/search?q=acute%20renal%20failure) and [acute kidney injury](https://www.google.com/search?q=acute+kidney+injury) 
 * Compare counts of results a PubMed. For example, compare number of results for [acute renal failure](http://www.ncbi.nlm.nih.gov/pubmed?term=acute%20renal%20failure) and [acute kidney injury](http://www.ncbi.nlm.nih.gov/pubmed/?term=acute+kidney+injury)
* Find canonical terms and synonyms at  http://www.ncbi.nlm.nih.gov/mesh
* Place synonymous concepts and abbreviations in parentheses
[UTH-NCCD (Users' Language)](https://sbmi.uth.edu/nccd/ehrusability/design/guidelines/Principles/language.htm)

## Flexibility and efficiency of use
* Forms avoid drop downs unless needed for space ([rationale](https://www.nngroup.com/articles/forms-vs-applications/))
* Numbers should be entered into textboxes ([How](http://stackoverflow.com/questions/25825843/restrict-user-to-put-value-in-range-in-html-input-type-number))

## Help and documentation
* [Timing guidelines for exposing hidden content](https://www.nngroup.com/articles/timing-exposing-content/) 
* Labels for links that indicate more information available should ideally be a verb such as '`show`', '`explain`',  and maybe a noun such as '`evidence`', '`source`'. As a last resort, a non-specific name can be used such as '`help`', '`information`'. 
 * Color should be dark blue, `color:#0022B4;`
* Link destinations should
 * Primarily go to either a short popup, or else a summary, such as a chart or table, that is located on owner’s server?
 * Secondarily go to a longer document that is authoritative and evidence-based (based on a systematic literature review)?
 * If a popup is used, place text in the title attribute with `title="blah, blah, blah"`. This will be picked up by [jquery-ui tooltip](https://jqueryui.com/tooltip/).

Special case is links to citations:
* Labels for links to citations should be in format of inline [Chicago Manual of Style](http://www.chicagomanualofstyle.org) and preferentially linked via [PMID or DOI](http://www.ncbi.nlm.nih.gov/pmc/pmctopmid). 
 * Color should be light blue, `color:#6DC6E7;`
 * Example code: `<sup class="citation">(<a href="http://pubmed.gov/18838716" title="Click to display source at PubMed in a new window" target="_blank" class="citation">USPSTF, 2008</a>)</sup>`

## Errors
* Error prevention is real-time using [AngularJS](https://angularjs.org/)([w3schools](http://www.w3schools.com/angular/angular_validation.asp)) and [HTML5](http://www.w3schools.com/js/js_validation.asp). Examples
 * `<div><label for="free">Free text example:</label><input name="free" ng-model="free" required><span ng-show="myForm.free.$untouched && myForm.free.$invalid" class="required">*</span>`
`</div>`
 * `<label for="race">Enter race/ethnicity:</label><select ng-model="race" name="race" required><option value="anglo">Anglo</option><option value="aa">African-American</option>
</select><span ng-show="myForm.race.$untouched && myForm.race.$invalid"  class="required">*</span>`
 * `<div style="text-align:left"><label for="age">Your age:</label><input type="number" name="age" ng-model="age" min="35" max="99" required title="This decision aid applied to women older than 35 years"><span ng-show="myForm.age.$invalid"  class="required">*</span></div>`
* Error messages and recovery - are messages clear and helpful per [guidelines](https://www.nngroup.com/articles/error-message-guidelines/)

## Other items
* Aesthetic and minimalist design
* User control and freedom
* Visibility of system status

