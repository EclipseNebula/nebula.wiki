

                
                <h1 id="firstHeading" class="firstHeading page-header">
                  <span dir="auto">Nebula Dialog</span>
                </h1>
                <div id="main-page-content">
                                    
                  
                  <div id="mw-content-text" lang="en" dir="ltr" class="mw-content-ltr"><p><a href="/Nebula" title="Nebula">&lt; Back to Nebula Main Page</a>
</p>
<h2><span class="mw-headline" id="Introduction">Introduction</span></h2>
<p><a href="/File:Dialog1.png" class="image"><img alt="Dialog1.png" src="/images/8/86/Dialog1.png" width="602" height="338"></a>
</p><p><a href="/File:Dialog2.png" class="image"><img alt="Dialog2.png" src="/images/6/62/Dialog2.png" width="400" height="221"></a>
</p><p><a href="/File:Dialog3.png" class="image"><img alt="Dialog3.png" src="/images/6/62/Dialog3.png" width="355" height="268"></a>
</p><p>Aims to create a trivial Task Dialog API for SWT as described at <a rel="nofollow" class="external free" href="https://msdn.microsoft.com/en-us/library/dn742499.aspx">https://msdn.microsoft.com/en-us/library/dn742499.aspx</a>.
</p><p>Inspired by the Oxbow Project (<a rel="nofollow" class="external free" href="https://github.com/eugener/oxbow">https://github.com/eugener/oxbow</a>)
</p>
<div id="toc" class="toc"><div id="toctitle"><h2>Contents</h2></div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="#Introduction"><span class="tocnumber">1</span> <span class="toctext">Introduction</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="#Usage"><span class="tocnumber">2</span> <span class="toctext">Usage</span></a>
<ul>
<li class="toclevel-2 tocsection-3"><a href="#Formatting"><span class="tocnumber">2.1</span> <span class="toctext">Formatting</span></a></li>
<li class="toclevel-2 tocsection-4"><a href="#Display_an_error"><span class="tocnumber">2.2</span> <span class="toctext">Display an error</span></a></li>
<li class="toclevel-2 tocsection-5"><a href="#Display_an_information"><span class="tocnumber">2.3</span> <span class="toctext">Display an information</span></a></li>
<li class="toclevel-2 tocsection-6"><a href="#Display_a_confirmation"><span class="tocnumber">2.4</span> <span class="toctext">Display a confirmation</span></a></li>
<li class="toclevel-2 tocsection-7"><a href="#Ask_for_a_choice_.28radio_button.29"><span class="tocnumber">2.5</span> <span class="toctext">Ask for a choice (radio button)</span></a></li>
<li class="toclevel-2 tocsection-8"><a href="#Ask_for_a_choice_.28vista_style.29"><span class="tocnumber">2.6</span> <span class="toctext">Ask for a choice (vista style)</span></a></li>
<li class="toclevel-2 tocsection-9"><a href="#Display_an_exception"><span class="tocnumber">2.7</span> <span class="toctext">Display an exception</span></a></li>
<li class="toclevel-2 tocsection-10"><a href="#Display_input"><span class="tocnumber">2.8</span> <span class="toctext">Display input</span></a></li>
<li class="toclevel-2 tocsection-11"><a href="#More_complex_stuffs"><span class="tocnumber">2.9</span> <span class="toctext">More complex stuffs</span></a></li>
</ul>
</li>
<li class="toclevel-1 tocsection-12"><a href="#i18n"><span class="tocnumber">3</span> <span class="toctext">i18n</span></a></li>
<li class="toclevel-1 tocsection-13"><a href="#Example"><span class="tocnumber">4</span> <span class="toctext">Example</span></a></li>
</ul>
</div>

<h2><span class="mw-headline" id="Usage">Usage</span></h2>
<h3><span class="mw-headline" id="Formatting">Formatting</span></h3>
<p>You can format the message using some pseudo-HTML tags&nbsp;:
</p>
<ul><li> <code>&lt;br/&gt;</code> for adding a line break</li>
<li> <code>&lt;i&gt;...&lt;/i&gt;</code> to render text in italic</li>
<li> <code>&lt;u&gt;...&lt;/u&gt;</code> to render text in underline</li>
<li> <code>&lt;b&gt;...&lt;/b&gt;</code> to render text in bold</li>
<li> <code>&lt;size&gt;...&lt;/size&gt;</code> to increase/decrease text size. You can use the following syntaxes&nbsp;: <code>&lt;size=10&gt; (10px), &lt;size=+4&gt;, &lt;size=-4&gt;</code></li>
<li> <code>&lt;color&gt;...&lt;/color&gt;</code> to change foreground color. You can use the following syntaxes&nbsp;: <code>&lt;color=#FFCCAA&gt;</code> (HTML color code),  <code>&lt;color=9,255,10&gt;</code> (RGB values) and  <code>&lt;color=aliceblue</code>&gt; (HTML color code)</li>
<li> <code>&lt;backgroundcolor&gt;...&lt;/backgroundcolor&gt;</code> to change background color. You can use the following syntaxes&nbsp;:  <code>&lt;backgroundcolor=#FFCCAA&gt;</code> (HTML color code),  <code>&lt;backgroundcolor=9,255,10&gt;</code> (RGB values) and  <code>&lt;backgroundcolor=aliceblue&gt;</code> (HTML color code)</li></ul>
<h3><span class="mw-headline" id="Display_an_error">Display an error</span></h3>
<p>The Dialog class provides 2 static methods&nbsp;:
</p>
<pre>public static void error(final String title, final String errorMessage);
public static void error(final Shell shell, final String title, final String errorMessage);
</pre>
<p>where <b>title</b> is the title of the dialog box, and <b>errorMessage</b> the error message to display. If no shell is specified, the dialog box will be an on-top window.
</p><p><b>Example:</b>
</p><p><a href="/File:Dialog4.png" class="image"><img alt="Dialog4.png" src="/images/9/95/Dialog4.png" width="548" height="150"></a>
</p>
<pre>Dialog.error("CRASH AND BURN&nbsp;!", "The application has performed an illegal action. This action has been logged and reported.");
</pre>
<h3><span class="mw-headline" id="Display_an_information">Display an information</span></h3>
<p>The Dialog class provides 2 static methods&nbsp;:
</p>
<pre>public static void inform(final String title, final String text);
public static void inform(final Shell shell, final String title, final String text);
</pre>
<p>where <b>title</b> is the title of the dialog box, and <b>text</b> is the text to display. If no shell is specified, the dialog box will be an on-top window.
</p><p><b>Example:</b>
</p><p><a href="/File:Dialog5.png" class="image"><img alt="Dialog5.png" src="/images/8/82/Dialog5.png" width="300" height="150"></a>
</p>
<pre> Dialog.inform("You've won!", "The game is over with the 15:3 score");
</pre>
<h3><span class="mw-headline" id="Display_a_confirmation">Display a confirmation</span></h3>
<p>The Dialog class provides 4 static methods&nbsp;:
</p>
<pre>public static boolean isConfirmed(final String title, final String text);
public static boolean isConfirmed(final Shell shell, final String title, final String text)
public static boolean isConfirmed(final String title, final String text, final int timer)
public static boolean isConfirmed(final Shell shell,final String title, final String text, final int timer)
</pre>
<p>where <b>title</b> is the title of the dialog box, and <b>text</b> is the text to display. If no shell is specified, the dialog box will be a on-top window. If a timer is specified, this is the time in second before the "Yes" button is enabled.
</p><p><b>Example:</b>
</p><p><a href="/File:Dialog6.png" class="image"><img alt="Dialog6.png" src="/images/f/f0/Dialog6.png" width="300" height="150"></a>
</p><p><a href="/File:Dialog7.png" class="image"><img alt="Dialog7.png" src="/images/0/0f/Dialog7.png" width="300" height="150"></a>
</p>
<pre>final boolean confirm = Dialog.isConfirmed("Are you sure you want to quit?", "Please do not quit yet!");
System.out.println("Choice is..." + confirm);
</pre>
<pre>final boolean choice = Dialog.isConfirmed("Are you sure you want to quit?", "Please do not quit yet!", 10);
System.out.println("Choice is..." + choice);
</pre>
<h3><span class="mw-headline" id="Ask_for_a_choice_.28radio_button.29">Ask for a choice (radio button)</span></h3>
<p>The Dialog class provides 2 static methods&nbsp;:
</p>
<pre>public static int radioChoice(final String title, final String text, final int defaultSelection, final String... values)
public static int radioChoice(final Shell shell, final String title, final String text, final int defaultSelection, final String... values)
</pre>
<p>where <b>title</b> is the title of the dialog box, <b>text</b> is the text to display, <b>defaultSelection</b> is the index of the default selection (0-based index) and <b>values</b> is a list of propositions. If no shell is specified, the dialog box will be an on-top window.
</p><p><b>Example:</b>
</p><p><a href="/File:Dialog8.png" class="image"><img alt="Dialog8.png" src="/images/f/f8/Dialog8.png" width="300" height="198"></a>
</p>
<pre>final int choice = Dialog.radioChoice("You've got selection to make", "Go ahead", 1, "Yes", "No", "May be");
System.out.println("Choice is..." + choice);
</pre>
<h3><span class="mw-headline" id="Ask_for_a_choice_.28vista_style.29">Ask for a choice (vista style)</span></h3>
<p>The Dialog class provides 2 static methods&nbsp;:
</p>
<pre>public static int choice(final String title, final String text, final int defaultSelection, final ChoiceItem... items);
public static int choice(final Shell shell, final String title, final String text, final int defaultSelection, final ChoiceItem... items)
</pre>
<p>where <b>title</b> is the title of the dialog box, <b>text</b> is the text to display, <b>defaultSelection</b> is the index of the default selection (0-based index) and <b>items</b> is a list of propositions.
</p><p><i>ChoiceItem</i> is a POJO used to display the proposition, which is composed of a short text and a description.
</p><p>If no shell is specified, the dialog box will be an on-top window.
</p><p><b>Example:</b>
</p><p><a href="/File:Dialog9.png" class="image"><img alt="Dialog9.png" src="/images/1/1f/Dialog9.png" width="355" height="268"></a>
</p>
<pre>final int choice = Dialog.choice("What do you want to do with your game in\nprogress?", "", 1, 
 new ChoiceItem("Exit and save my game", "Save your game in progress, then exit. " + "This will\noverwrite any previously saved games."),
 new ChoiceItem("Exit and don't save", "Exit without saving your game. " + "This is counted\nas a loss in your statistics."), 
 new ChoiceItem("Don't exit", "Return to your game progress"));
</pre>
<pre>System.out.println("Choice is..." + choice);
</pre>
<h3><span class="mw-headline" id="Display_an_exception">Display an exception</span></h3>
<p>The Dialog class provides 1 static methods&nbsp;:
</p>
<pre>public static void showException(final Throwable exception)
</pre>
<p>where <b>exception</b> is the exception to display.
</p><p><b>Example:</b>
</p><p><a href="/File:Dialog10.png" class="image"><img alt="Dialog10.png" src="/images/d/d3/Dialog10.png" width="602" height="338"></a>
</p><p><a href="/File:Dialog11.png" class="image"><img alt="Dialog11.png" src="/images/6/66/Dialog11.png" width="300" height="150"></a>
</p>
<pre>try {
	new BigDecimal("seven");
} catch (final Throwable ex) {
	Dialog.showException(ex);
}
</pre>
<h3><span class="mw-headline" id="Display_input">Display input</span></h3>
<p>The Dialog class provides 2 static methods&nbsp;:
</p>
<pre>public static String ask(final String title, final String text, final String defaultValue)
public static String ask(final Shell shell, final String title, final String text, final String defaultValue)
</pre>
<p>where <b>title</b> is the title of the dialog box, <b>text</b> is the text to display and <b>defaultValue</b> is the default value of the input box. If no shell is specified, the dialog box will be an on-top window.
</p><p><b>Example:</b>
</p><p><a href="/File:Dialog12.png" class="image"><img alt="Dialog12.png" src="/images/e/eb/Dialog12.png" width="300" height="161"></a>
</p>
<pre>final String input = Dialog.ask("Enter you name", "or any other text if you prefer", "Laurent CARON");
System.out.println("Choice is..." + input);
</pre>
<h3><span class="mw-headline" id="More_complex_stuffs">More complex stuffs</span></h3>
<p>A dialog box is composed of 2 parts&nbsp;:
</p>
<ul><li> A message area</li>
<li> A footer area</li></ul>
<p><a href="/File:Dialog13.png" class="image"><img alt="Dialog13.png" src="/images/e/ef/Dialog13.png" width="721" height="309"></a>
</p><p><b>Message Area</b>
</p><p>A message area is composed of 3 or 4 parts&nbsp;:
</p>
<ul><li> A title</li>
<li> An icon</li>
<li> A text</li>
<li> Possibly a progress bar</li></ul>
<p><br>
Each setter returns the message area object, so you can join statements.
</p><p><b>Footer Area</b>
</p><p>A footer area is composed of different optional parts
</p>
<ul><li> A checkbox&nbsp;: use by the method <code>addCheckbox(text, default selection)</code></li>
<li> A list of button labels&nbsp;: use the method <code>setButtonLabels (String... labels)</code></li>
<li> A collapsable section
<ul><li> Use <code>setExpanded(boolean expanded)</code> to set the collapse/expanded state</li>
<li> Use <code>setDetailText(String text)</code> to set the text displayed when the panel is expanded</li></ul></li>
<li> A footer
<ul><li> Use <code>setFooterText(String text)</code> to set the text displayed in the footer</li>
<li> Use <code>setImage(Image image)</code> to set the image displayed in the footer, on the left side</li></ul></li></ul>
<p><br>
Each setter returns the footer area object, so you can join statements.
</p><p><b>End</b>
</p><p>Once the message area and the footer area are built, use the method <code>show()</code> to open the dialog box. It returns the zero-based index of the selected button. You can also set the minimum height and width of the dialog box (by using the appropriate setters) or specifiy the buttons (by using a value of the enumeration OpalDialogType&nbsp;: CLOSE, NO_BUTTON, OK, OK_CANCEL, SELECT_CANCEL, SELECT_CANCEL, YES_NO).
</p><p><b>Examples</b>
</p><p><a href="/File:Dialog14.png" class="image"><img alt="Dialog14.png" src="/images/b/bb/Dialog14.png" width="400" height="150"></a>
</p>
<pre>final Dialog dialog = new Dialog();
dialog.setTitle("Copying...");
dialog.setMinimumWidth(400);
dialog.getMessageArea().setTitle("Copying files") //
.setIcon(Display.getCurrent().getSystemImage(SWT.ICON_INFORMATION)) //
.setText("Location&nbsp;: from 'Others' to 'Others'<br>" + //
"File Name&nbsp;: <b>photo.jpg</b>").//
addProgressBar(0, 100, 0);
</pre>
<p><a href="/File:Dialog15.png" class="image"><img alt="Dialog15.png" src="/images/6/63/Dialog15.png" width="400" height="221"></a>
</p>
<pre>final Dialog dialog = new Dialog();
dialog.setTitle("Security Warning");
dialog.setMinimumWidth(400);
dialog.getMessageArea().setTitle("The publisher cannot be verified.\nDo you want to run this software?") //
.setIcon(Display.getCurrent().getSystemImage(SWT.ICON_WARNING)) //
.setText("Name: C:\\Program Files\\eclipse\\eclipse.exe<br>" + //
"Publisher: <b>Unknown Publisher</b><br>" + //
"Type: Application<br>");

dialog.getFooterArea().addCheckBox("Always ask before opening this file", false).setButtonLabels("Run", "Cancel");
dialog.show();
</pre>
<p><a href="/File:Dialog16.png" class="image"><img alt="Dialog16.png" src="/images/b/b7/Dialog16.png" width="548" height="184"></a>
</p>
<pre>final Dialog dialog = new Dialog();
dialog.setTitle("Application Error");
dialog.getMessageArea().setTitle("CRASH AND BURN&nbsp;!").//
setText("The application has performed an illegal action. This action has been logged and reported.").//
setIcon(Display.getCurrent().getSystemImage(SWT.ICON_ERROR));
dialog.setButtonType(OpalDialogType.OK);
dialog.getFooterArea().setExpanded(false).addCheckBox("Don't show me this error next time", true).setDetailText("More explanations to come...");
dialog.getFooterArea().setFooterText("Your application crashed because a developer forgot to write a unit test").//
setIcon(SWTGraphicUtil.createImage("org/mihalis/opal/OpalDialog/warning.png"));
dialog.show();
</pre>
<h2><span class="mw-headline" id="i18n">i18n</span></h2>
<p>Common text in the dialog can be shown in any language by putting locale specific resource bundle named opal_&lt;locale_id&gt;.properties on the classpath and switching default locale. The library has following built-in bundles under ’src/main/resources’: (pari Bundle/Locale)
</p>
<ul><li> Default /en</li>
<li> Spanish/es</li>
<li> French/fr</li>
<li> Italian/it</li>
<li> German/de</li>
<li> Polish/pl</li>
<li> Chinese/cn</li>
<li> Portuguese Brazil/pt_BR</li></ul>
<p><br>
More info about on Java i18n support can be found at <a rel="nofollow" class="external free" href="https://docs.oracle.com/javase/tutorial/i18n/resbundle/propfile.html">https://docs.oracle.com/javase/tutorial/i18n/resbundle/propfile.html</a>
</p>
<h2><span class="mw-headline" id="Example">Example</span></h2>
<p>An example called OpalDialogSnippet.java is available in the plugin org.eclipse.nebula.widgets.opal.dialog.snippets.
</p><p>An example is also available here&nbsp;: <a rel="nofollow" class="external text" href="https://github.com/eclipse/nebula/blob/master/widgets/opal/dialog/org.eclipse.nebula.widgets.opal.dialog.snippets/src/org/eclipse/nebula/widgets/opal/dialog/snippets/OpalDialogSnippet.java">OpalDialogSnippet.java</a>
</p>
<!-- 
NewPP limit report
Cached time: 20240525025628
Cache expiry: 86400
Dynamic content: false
CPU time usage: 0.236 seconds
Real time usage: 0.311 seconds
Preprocessor visited node count: 177/1000000
Preprocessor generated node count: 336/1000000
Post‐expand include size: 0/2097152 bytes
Template argument size: 0/2097152 bytes
Highest expansion depth: 2/40
Expensive parser function count: 0/100
-->

<!-- 
Transclusion expansion time report (%,ms,calls,template)
100.00%    0.000      1 - -total
-->

<!-- Saved in parser cache with key my_wiki:pcache:idhash:57157-0!*!0!!en!5!* and timestamp 20240525025628 and revision id 438768
 -->
</div>
                                      <!-- catlinks -->
                    <div id="catlinks" class="catlinks catlinks-allhidden"></div>                     <!-- /catlinks -->
                                  </div>
              