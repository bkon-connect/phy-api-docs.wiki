
The `Tap Action` resource is special in the sense that it is only created/read/updated/destroyed through other resources.  Currently, this is restricted to `Destination` resources.

The workflow to create a `Destination` on all future resources is done by passing up:

(1) `tapActionActive: <boolean>` to flag if we should have it on or off

(2) `tapAction: <object>` an object of attributes to put on the `Tap Action`

When updating a `Destination` with a `Tap Action` that does not currently have one, a new `Tap Action` will be created and bound.

A `Tap Action` must have a valid `actionType` to be saved and set. There are currently four types of `Tap Actions`

### Tap To Call
<table>
  <tr>
    <th>Parameter</th>
    <th>Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>"actionType"</td>
    <td>"Call"</td>
    <td>`String` - Required.</td>
  </tr>
  <tr>
    <td>"to"</td>
    <td>"111-111-1111"</td>
    <td>`String`</td>
  </tr>
</table>

### Tap To Email
<table>
  <tr>
    <th>Parameter</th>
    <th>Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>"actionType"</td>
    <td>"Email"</td>
    <td>`String` - Required.</td>
  </tr>
  <tr>
    <td>"to"</td>
    <td>"to.tim@test.com"</td>
    <td>`String`</td>
  </tr>
  <tr>
    <td>"cc"</td>
    <td>"copied.carl@test.com"</td>
    <td>`String`</td>
  </tr>
  <tr>
    <td>"bcc"</td>
    <td>"blind.copied.carol@test.com"</td>
    <td>`String`</td>
  </tr>
  <tr>
    <td>"subject"</td>
    <td>"Sample Subject"</td>
    <td>`String` Cannot have an email address included</td>
  </tr>
  <tr>
    <td>"body"</td>
    <td>"Bountiful Body of Beauty"</td>
    <td>`String` Cannot have an email address included</td>
  </tr>
</table>


### Tap To Text (SMS)
<table>
  <tr>
    <th>Parameter</th>
    <th>Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>"actionType"</td>
    <td>"Sms"</td>
    <td>`String` - Required.</td>
  </tr>
  <tr>
    <td>"to"</td>
    <td>"111-111-1111"</td>
    <td>`String`</td>
  </tr>
  <tr>
    <td>"message"</td>
    <td>"Meaningful Message"</td>
    <td>`String`</td>
  </tr>
</table>

### Developer's Webhook
<table>
  <tr>
    <th>Parameter</th>
    <th>Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>"actionType"</td>
    <td>"Webhook"</td>
    <td>`String` - Required.</td>
  </tr>
  <tr>
    <td>"method"</td>
    <td>"POST"</td>
    <td>`String` Options: [`POST`, `GET] - Required.</td>
  </tr>
  <tr>
    <td>"payloadUrl"</td>
    <td>"http://example.com"</td>
    <td>`String` - Required </td>
  </tr>

  <tr>
    <td>"contentType"</td>
    <td>"application/json"</td>
    <td>`String` Options: ['application/json', 'application/x-www-form-urlencoded']</td>
  </tr>
  <tr>
    <td>"successMessage"</td>
    <td>"Woooooooo"</td>
    <td>`String`</td>
  </tr>
  <tr>
    <td>"loadingMessage"</td>
    <td>"Please wait..."</td>
    <td>`String`</td>
  </tr>
  <tr>
    <td>"failureMessage"</td>
    <td>"Oops! An error occurred"</td>
    <td>`String`</td>
  </tr>
</table>