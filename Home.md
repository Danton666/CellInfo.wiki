<!DOCTYPE html>
<html dir="ltr" lang="en"><head>
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
    <meta name="google-signin-client-id" content="721724668570-nbkv1cfusk7kk4eni4pjvepaus73b13t.apps.googleusercontent.com">
    <meta name="google-signin-scope" content="profile email https://www.googleapis.com/auth/developerprofiles https://www.googleapis.com/auth/developerprofiles.award">
    
    <meta charset="utf-8">
    <meta content="IE=Edge" http-equiv="X-UA-Compatible">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    

    <link rel="manifest" href="https://source.android.com/_pwa/androidsource/manifest.json" crossorigin="use-credentials">
    <link rel="preconnect" href="https://www.gstatic.com/" crossorigin="">
    <link rel="preconnect" href="https://fonts.gstatic.com/" crossorigin="">
    <link rel="preconnect" href="https://fonts.googleapis.com/" crossorigin="">
    <link rel="preconnect" href="https://apis.google.com/" crossorigin="">
    <link rel="preconnect" href="https://www.google-analytics.com/" crossorigin=""><link rel="stylesheet" href="aosp-code-style_files/css_002.css">
      <link rel="stylesheet" href="aosp-code-style_files/css.css"><link rel="stylesheet" href="aosp-code-style_files/app.css">
      <link rel="shortcut icon" href="https://www.gstatic.com/devrel-devsite/prod/ved68c5b45247708d39b942409c0b0cad28e05b5ea44da81f3513279ef6e829a1/androidsource/images/favicon.png">
    <link rel="apple-touch-icon" href="https://www.gstatic.com/devrel-devsite/prod/ved68c5b45247708d39b942409c0b0cad28e05b5ea44da81f3513279ef6e829a1/androidsource/images/touchicon-180.png"><link rel="canonical" href="https://source.android.com/setup/contribute/code-style"><link rel="search" type="application/opensearchdescription+xml" title="Android Open Source Project" href="https://source.android.com/s/opensearch.xml">
      

<title>AOSP Java Code Style for Contributors &nbsp;|&nbsp; Android Open Source Project</title>


  
    
    
    
  

    <script type="text/javascript" async="" src="aosp-code-style_files/linkid.js" nonce=""></script><script src="aosp-code-style_files/cbgapi.loaded_0" nonce="" async=""></script><script src="aosp-code-style_files/devsite_app_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_app_custom_elements_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_a11y_announce_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_analytics_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_badger_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_book_nav_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_bookmark_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_code_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_content_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_feedback_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_footer_linkboxes_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_footer_promos_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_footer_utility_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_hats_survey_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_header_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_heading_link_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_language_selector_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_notification_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_panel_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_progress_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_recommendations_sidebar_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_search_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_select_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_sitemask_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_snackbar_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_tabs_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_thumb_rating_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_toc_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_tooltip_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_user_module.js" nonce=""></script><script src="aosp-code-style_files/analytics.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_badge_awarded_module.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_dialog_module.js" nonce=""></script><script async="" src="aosp-code-style_files/lazy.js" nonce=""></script><script src="aosp-code-style_files/devsite_devsite_spinner_module.js" nonce=""></script><script type="text/javascript" charset="UTF-8" nonce="" src="aosp-code-style_files/client.js" gapi_processed="true"></script><style type="text/css"></style><meta property="og:title" content="AOSP Java Code Style for Contributors &nbsp;|&nbsp; Android Open Source Project"><meta property="og:url" content="https://source.android.com/setup/contribute/code-style"><meta property="og:locale" content="en"></head>
  <body class="" template="page" theme="androidsource-theme" type="article" layout="docs" ready="" style="--devsite-js-header-height: 157px;">
    <devsite-progress id="app-progress"></devsite-progress>
  
    <section class="devsite-wrapper">
      
      <section id="gc-wrapper" style="margin-top: 157px;">
        <main role="main" class="devsite-main-content" has-book-nav="">
          
          
          
          <devsite-content>
            
              

















<article class="devsite-article">
  
  
  

  
  
    
  
  
    <h1 class="devsite-page-title">Java Code Style for Android Developers</h1>
  
  
  <devsite-toc class="devsite-nav devsite-toc-embedded" depth="2" devsite-toc-embedded="" expandable="" visible=""><ul class="devsite-nav-list"><li class="devsite-nav-item devsite-nav-heading devsite-toc-toggle" role="heading" aria-level="2"><span class="devsite-nav-title"><span class="devsite-nav-text">On this page</span></span><button type="button" title="Expand/collapse contents" class="devsite-nav-show-all button-transparent material-icons"></button></li><li class="devsite-nav-item" visible=""><a href="#be-consistent" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="0" track-type="navigation" track-name="embeddedNav" track-metadata-position="0" track-metadata-link-destination="#be-consistent"><span class="devsite-nav-text" tooltip="">Be consistent</span></a></li><li class="devsite-nav-item" visible=""><a href="#java-language-rules" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="1" track-type="navigation" track-name="embeddedNav" track-metadata-position="1" track-metadata-link-destination="#java-language-rules"><span class="devsite-nav-text" tooltip="">Java language rules</span></a><ul class="devsite-nav-list"><li class="devsite-nav-item" visible=""><a href="#dont-ignore-exceptions" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="1.0" track-type="navigation" track-name="embeddedNav" track-metadata-position="1.0" track-metadata-link-destination="#dont-ignore-exceptions"><span class="devsite-nav-text" tooltip="">Don't ignore exceptions</span></a></li><li class="devsite-nav-item" visible=""><a href="#dont-catch-generic-exception" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="1.1" track-type="navigation" track-name="embeddedNav" track-metadata-position="1.1" track-metadata-link-destination="#dont-catch-generic-exception"><span class="devsite-nav-text" tooltip="">Don't catch generic exceptions</span></a></li><li class="devsite-nav-item" visible=""><a href="#dont-use-finalizers" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="1.2" track-type="navigation" track-name="embeddedNav" track-metadata-position="1.2" track-metadata-link-destination="#dont-use-finalizers"><span class="devsite-nav-text" tooltip="">Don't use finalizers</span></a></li><li class="devsite-nav-item" visible=""><a href="#fully-qualify-imports" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="1.3" track-type="navigation" track-name="embeddedNav" track-metadata-position="1.3" track-metadata-link-destination="#fully-qualify-imports"><span class="devsite-nav-text" tooltip="">Fully qualify imports</span></a></li></ul></li><li class="devsite-nav-item" visible=""><a href="#java-library-rules" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="2" track-type="navigation" track-name="embeddedNav" track-metadata-position="2" track-metadata-link-destination="#java-library-rules"><span class="devsite-nav-text" tooltip="">Java library rules</span></a></li><li class="devsite-nav-item" visible=""><a href="#java-style-rules" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3" track-type="navigation" track-name="embeddedNav" track-metadata-position="3" track-metadata-link-destination="#java-style-rules"><span class="devsite-nav-text" tooltip="">Java style rules</span></a><ul class="devsite-nav-list"><li class="devsite-nav-item"><a href="#use-javadoc-standard-comments" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3.0" track-type="navigation" track-name="embeddedNav" track-metadata-position="3.0" track-metadata-link-destination="#use-javadoc-standard-comments"><span class="devsite-nav-text" tooltip="">Use Javadoc standard comments</span></a></li><li class="devsite-nav-item"><a href="#write-short-methods" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3.1" track-type="navigation" track-name="embeddedNav" track-metadata-position="3.1" track-metadata-link-destination="#write-short-methods"><span class="devsite-nav-text" tooltip="">Write short methods</span></a></li><li class="devsite-nav-item"><a href="#define-fields-in-standard-places" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3.2" track-type="navigation" track-name="embeddedNav" track-metadata-position="3.2" track-metadata-link-destination="#define-fields-in-standard-places"><span class="devsite-nav-text" tooltip="">     Define fields in standard places   </span></a></li><li class="devsite-nav-item"><a href="#limit-variable-scope" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3.3" track-type="navigation" track-name="embeddedNav" track-metadata-position="3.3" track-metadata-link-destination="#limit-variable-scope"><span class="devsite-nav-text" tooltip="">Limit variable scope</span></a></li><li class="devsite-nav-item"><a href="#order-import-statements" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3.4" track-type="navigation" track-name="embeddedNav" track-metadata-position="3.4" track-metadata-link-destination="#order-import-statements"><span class="devsite-nav-text" tooltip="">Order import statements</span></a></li><li class="devsite-nav-item"><a href="#use-spaces-for-indentation" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3.5" track-type="navigation" track-name="embeddedNav" track-metadata-position="3.5" track-metadata-link-destination="#use-spaces-for-indentation"><span class="devsite-nav-text" tooltip="">Use spaces for indentation</span></a></li><li class="devsite-nav-item"><a href="#follow-field-naming-conventions" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3.6" track-type="navigation" track-name="embeddedNav" track-metadata-position="3.6" track-metadata-link-destination="#follow-field-naming-conventions"><span class="devsite-nav-text" tooltip="">Follow field naming conventions</span></a></li><li class="devsite-nav-item"><a href="#use-standard-brace-style" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3.7" track-type="navigation" track-name="embeddedNav" track-metadata-position="3.7" track-metadata-link-destination="#use-standard-brace-style"><span class="devsite-nav-text" tooltip="">Use standard brace style</span></a></li><li class="devsite-nav-item"><a href="#limit-line-length" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3.8" track-type="navigation" track-name="embeddedNav" track-metadata-position="3.8" track-metadata-link-destination="#limit-line-length"><span class="devsite-nav-text" tooltip="">Limit line length</span></a></li><li class="devsite-nav-item"><a href="#use-standard-java-annotations" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3.9" track-type="navigation" track-name="embeddedNav" track-metadata-position="3.9" track-metadata-link-destination="#use-standard-java-annotations"><span class="devsite-nav-text" tooltip="">Use standard Java annotations</span></a></li><li class="devsite-nav-item"><a href="#treat-acronyms-as-words" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3.10" track-type="navigation" track-name="embeddedNav" track-metadata-position="3.10" track-metadata-link-destination="#treat-acronyms-as-words"><span class="devsite-nav-text" tooltip="">Treat acronyms as words</span></a></li><li class="devsite-nav-item"><a href="#use-todo-comments" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3.11" track-type="navigation" track-name="embeddedNav" track-metadata-position="3.11" track-metadata-link-destination="#use-todo-comments"><span class="devsite-nav-text" tooltip="">Use TODO comments</span></a></li><li class="devsite-nav-item"><a href="#log-sparingly" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="3.12" track-type="navigation" track-name="embeddedNav" track-metadata-position="3.12" track-metadata-link-destination="#log-sparingly"><span class="devsite-nav-text" tooltip="">Log sparingly</span></a></li></ul></li><li class="devsite-nav-item"><a href="#javatests-style-rules" class="devsite-nav-title gc-analytics-event" data-category="Site-Wide Custom Events" data-action="click" data-label="Embedded nav" data-value="4" track-type="navigation" track-name="embeddedNav" track-metadata-position="4" track-metadata-link-destination="#javatests-style-rules"><span class="devsite-nav-text" tooltip="">Javatests style rules</span></a></li><li class="devsite-toc-toggle"><button type="button" class="button-flat devsite-nav-more-items material-icons" track-type="navigation" track-name="embeddedNavExpand" title="Expand/collapse contents"></button></li></ul></devsite-toc>

  

  <div class="devsite-article-body clearfix
    ">

    
      
  <!--
      Copyright 2017 The Android Open Source Project

      Licensed under the Apache License, Version 2.0 (the "License");
      you may not use this file except in compliance with the License.
      You may obtain a copy of the License at

          http://www.apache.org/licenses/LICENSE-2.0

      Unless required by applicable law or agreed to in writing, software
      distributed under the License is distributed on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
      See the License for the specific language governing permissions and
      limitations under the License.
  -->









    

    

<h2 id="java-language-rules" data-text="Java language rules" role="presentation"><span class="devsite-heading" role="heading" aria-level="2">Java language rules</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Java language rules" data-title="Copy link to this section: Java language rules" data-id="java-language-rules"></button></h2>

  <p>
    Android follows standard Java coding conventions with the additional rules
    described below.
  </p>

  <h3 id="dont-ignore-exceptions" data-text="Don't ignore exceptions" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Don't ignore exceptions</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Don't ignore exceptions" data-title="Copy link to this section: Don't ignore exceptions" data-id="dont-ignore-exceptions"></button></h3>

    <p>
      It can be tempting to write code that ignores an exception, such as:
    </p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="pln">&nbsp; </span><span class="kwd">void</span><span class="pln"> setServerPort</span><span class="pun">(</span><span class="typ">String</span><span class="pln"> value</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; </span><span class="kwd">try</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; serverPort </span><span class="pun">=</span><span class="pln"> </span><span class="typ">Integer</span><span class="pun">.</span><span class="pln">parseInt</span><span class="pun">(</span><span class="pln">value</span><span class="pun">);</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"> </span><span class="kwd">catch</span><span class="pln"> </span><span class="pun">(</span><span class="typ">NumberFormatException</span><span class="pln"> e</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"> </span><span class="pun">}</span><span class="pln"><br>&nbsp; </span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>

    <p>
      Don't do this. While you may think your code will never encounter this
      error condition or that it isn't important to handle it, ignoring this type of
      exception creates mines in your code for someone else to
      trigger some day. You must handle every exception in your code in a
      principled way; the specific handling varies depending on the case.
    </p>

    <p class="inline-block">
      "<em>Anytime somebody has an empty catch clause they should have a creepy
      feeling. There are definitely times when it is actually the correct
      thing to do, but at least you have to think about it. In Java you can't
      escape the creepy feeling.</em>" —
      <a href="http://www.artima.com/intv/solid4.html" class="external">James
      Gosling</a>
    </p>

    <p>Acceptable alternatives (in order of preference) are:</p>

    <ul>
      <li>Throw the exception up to the caller of your method.
<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="pln">&nbsp; </span><span class="kwd">void</span><span class="pln"> setServerPort</span><span class="pun">(</span><span class="typ">String</span><span class="pln"> value</span><span class="pun">)</span><span class="pln"> </span><span class="kwd">throws</span><span class="pln"> </span><span class="typ">NumberFormatException</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; serverPort </span><span class="pun">=</span><span class="pln"> </span><span class="typ">Integer</span><span class="pun">.</span><span class="pln">parseInt</span><span class="pun">(</span><span class="pln">value</span><span class="pun">);</span><span class="pln"><br>&nbsp; </span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>
      </li>
      <li>
        Throw a new exception that's appropriate to your level of abstraction.
<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="pln">&nbsp; </span><span class="kwd">void</span><span class="pln"> setServerPort</span><span class="pun">(</span><span class="typ">String</span><span class="pln"> value</span><span class="pun">)</span><span class="pln"> </span><span class="kwd">throws</span><span class="pln"> </span><span class="typ">ConfigurationException</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">try</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; serverPort </span><span class="pun">=</span><span class="pln"> </span><span class="typ">Integer</span><span class="pun">.</span><span class="pln">parseInt</span><span class="pun">(</span><span class="pln">value</span><span class="pun">);</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"> </span><span class="kwd">catch</span><span class="pln"> </span><span class="pun">(</span><span class="typ">NumberFormatException</span><span class="pln"> e</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; </span><span class="kwd">throw</span><span class="pln"> </span><span class="kwd">new</span><span class="pln"> </span><span class="typ">ConfigurationException</span><span class="pun">(</span><span class="str">"Port "</span><span class="pln"> </span><span class="pun">+</span><span class="pln"> value </span><span class="pun">+</span><span class="pln"> </span><span class="str">" is not valid."</span><span class="pun">);</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"><br>&nbsp; </span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>
      </li>
      <li>
        Handle the error gracefully and substitute an appropriate value in the
        <code translate="no" dir="ltr">catch {}</code> block.
<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="pln">&nbsp; </span><span class="com">/** Set port. If value is not a valid number, 80 is substituted. */</span><span class="pln"><br><br>&nbsp; </span><span class="kwd">void</span><span class="pln"> setServerPort</span><span class="pun">(</span><span class="typ">String</span><span class="pln"> value</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">try</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; serverPort </span><span class="pun">=</span><span class="pln"> </span><span class="typ">Integer</span><span class="pun">.</span><span class="pln">parseInt</span><span class="pun">(</span><span class="pln">value</span><span class="pun">);</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"> </span><span class="kwd">catch</span><span class="pln"> </span><span class="pun">(</span><span class="typ">NumberFormatException</span><span class="pln"> e</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; serverPort </span><span class="pun">=</span><span class="pln"> </span><span class="lit">80</span><span class="pun">;</span><span class="pln"> &nbsp;</span><span class="com">// default port for server</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"><br>&nbsp; </span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>
      </li>
      <li>
        Catch the exception and throw a new instance of <code translate="no" dir="ltr">RuntimeException</code>.
        This is dangerous, so do it only if you are positive that if this
        error occurs, the appropriate thing to do is crash.

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="pln">&nbsp; </span><span class="com">/** Set port. If value is not a valid number, die. */</span><span class="pln"><br><br>&nbsp; </span><span class="kwd">void</span><span class="pln"> setServerPort</span><span class="pun">(</span><span class="typ">String</span><span class="pln"> value</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">try</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; serverPort </span><span class="pun">=</span><span class="pln"> </span><span class="typ">Integer</span><span class="pun">.</span><span class="pln">parseInt</span><span class="pun">(</span><span class="pln">value</span><span class="pun">);</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"> </span><span class="kwd">catch</span><span class="pln"> </span><span class="pun">(</span><span class="typ">NumberFormatException</span><span class="pln"> e</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; </span><span class="kwd">throw</span><span class="pln"> </span><span class="kwd">new</span><span class="pln"> </span><span class="typ">RuntimeException</span><span class="pun">(</span><span class="str">"port "</span><span class="pln"> </span><span class="pun">+</span><span class="pln"> value </span><span class="str">" is invalid, "</span><span class="pun">,</span><span class="pln"> e</span><span class="pun">);</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"><br>&nbsp; </span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>
        <aside class="note">
          <strong>Note:</strong> The original exception is passed to the
          constructor for <code translate="no" dir="ltr">RuntimeException</code>. If your code must compile under
          Java 1.3, you must omit the exception that is the cause.
        </aside>
      </li>
      <li>
        As a last resort, if you're confident that ignoring the exception is
        appropriate then you may ignore it, but you must also comment why with
        a good reason.
<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="com">/** If value is not a valid number, original port number is used. */</span><span class="pln"><br><br></span><span class="kwd">void</span><span class="pln"> setServerPort</span><span class="pun">(</span><span class="typ">String</span><span class="pln"> value</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">try</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; serverPort </span><span class="pun">=</span><span class="pln"> </span><span class="typ">Integer</span><span class="pun">.</span><span class="pln">parseInt</span><span class="pun">(</span><span class="pln">value</span><span class="pun">);</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"> </span><span class="kwd">catch</span><span class="pln"> </span><span class="pun">(</span><span class="typ">NumberFormatException</span><span class="pln"> e</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; </span><span class="com">// Method is documented to just ignore invalid user input.</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; </span><span class="com">// serverPort will just be unchanged.</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>
      </li>
    </ul>

  <h3 id="dont-catch-generic-exception" data-text="Don't catch generic exceptions" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Don't catch generic exceptions</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Don't catch generic exceptions" data-title="Copy link to this section: Don't catch generic exceptions" data-id="dont-catch-generic-exception"></button></h3>

    <p>
      It can be tempting to be lazy when catching exceptions and do
      something like this:
    </p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="pln">&nbsp; </span><span class="kwd">try</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; someComplicatedIOFunction</span><span class="pun">();</span><span class="pln"> &nbsp; &nbsp; &nbsp; &nbsp;</span><span class="com">// may throw IOException</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; someComplicatedParsingFunction</span><span class="pun">();</span><span class="pln"> &nbsp; </span><span class="com">// may throw ParsingException</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; someComplicatedSecurityFunction</span><span class="pun">();</span><span class="pln"> &nbsp;</span><span class="com">// may throw SecurityException</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; </span><span class="com">// phew, made it all the way</span><span class="pln"><br>&nbsp; </span><span class="pun">}</span><span class="pln"> </span><span class="kwd">catch</span><span class="pln"> </span><span class="pun">(</span><span class="typ">Exception</span><span class="pln"> e</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; </span><span class="com">// I'll just catch all exceptions</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; handleError</span><span class="pun">();</span><span class="pln"> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</span><span class="com">// with one generic handler!</span><span class="pln"><br>&nbsp; </span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>

    <p>
      Don't do this. In almost all cases, it's inappropriate to catch generic
      <code translate="no" dir="ltr">Exception</code> or <code translate="no" dir="ltr">Throwable</code> (preferably not <code translate="no" dir="ltr">Throwable</code>
      because it includes
      <code translate="no" dir="ltr">Error</code> exceptions). It's dangerous because it means that exceptions
      you never expected (including runtime exceptions like <code translate="no" dir="ltr">ClassCastException</code>)
      get caught in app-level error handling. It obscures the failure-
      handling properties of your code, meaning if someone adds a new type of
      exception in the code you're calling, the compiler won't point out
      that you need to handle the error differently. In most cases you
      shouldn't be handling different types of exceptions in the same way.
    </p>

    <p>
      The rare exception to this rule is test code and top-level code where
      you want to catch all kinds of errors (to prevent them from showing up
      in a UI, or to keep a batch job running). In these cases, you may catch
      generic <code translate="no" dir="ltr">Exception</code> (or <code translate="no" dir="ltr">Throwable</code>) and handle the error appropriately.
      Think carefully before doing this, though, and put in comments
      explaining why it's safe in this context.
    </p>

    <p>Alternatives to catching generic exceptions:</p>

    <ul>
      <li>
        Catch each exception separately as part of a multi-catch block, for example:
<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="kwd">try</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">...</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"> </span><span class="kwd">catch</span><span class="pln"> </span><span class="pun">(</span><span class="typ">ClassNotFoundException</span><span class="pln"> </span><span class="pun">|</span><span class="pln"> </span><span class="typ">NoSuchMethodException</span><span class="pln"> e</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">...</span><span class="pln"><br></span><span class="pun">}</span></pre></devsite-code>
      </li>
      <li>
        Refactor your code to have more fine-grained error handling, with
        multiple try blocks. Split up the IO from the parsing, and handle errors
        separately in each case.
      </li>
      <li>
        Rethrow the exception. Many times you don't need to catch the
        exception at this level anyway, just let the method throw it.
      </li>
    </ul>

    <p>
      Remember that exceptions are your friend! When the compiler complains that you're
      not catching an exception, don't scowl. Smile! The compiler just made it
      easier for you to catch runtime problems in your code.
    </p>

  <h3 id="dont-use-finalizers" data-text="Don't use finalizers" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Don't use finalizers</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Don't use finalizers" data-title="Copy link to this section: Don't use finalizers" data-id="dont-use-finalizers"></button></h3>

    <p>
      Finalizers are a way to have a chunk of code executed when an object is
      garbage collected. While finalizers can be handy for cleanup
      (particularly of external resources), there are no guarantees as to when
      a finalizer will be called (or even that it will be called at all).
    </p>

    <p>
      Android doesn't use finalizers. In most cases, you can use
      good exception handling instead. If you absolutely need a finalizer,
      define a <code translate="no" dir="ltr">close()</code> method (or the like) and document exactly when that
      method needs to be called (see
      <a href="https://developer.android.com/reference/java/io/InputStream?hl=en" class="external">InputStream</a> for an example). In this case,
      it's appropriate but not required to print a short log message from the
      finalizer, as long as it's not expected to flood the logs.
    </p>

  <h3 id="fully-qualify-imports" data-text="Fully qualify imports" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Fully qualify imports</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Fully qualify imports" data-title="Copy link to this section: Fully qualify imports" data-id="fully-qualify-imports"></button></h3>

    <p>
      When you want to use class <code translate="no" dir="ltr">Bar</code> from package <code translate="no" dir="ltr">foo</code>, there are two
      possible ways to import it:
    </p>

    <ul>
      <li><code translate="no" dir="ltr">import foo.*;</code>
        <p>Potentially reduces the number of import statements.</p>
      </li>
      <li><code translate="no" dir="ltr">import foo.Bar;</code>
        <p>
          Makes it obvious what classes are used and the code is more
          readable for maintainers.
        </p>
      </li>
    </ul>

    <p>
      Use <code translate="no" dir="ltr">import foo.Bar;</code> for importing all Android code. An
      explicit exception is made for Java standard libraries (<code translate="no" dir="ltr">java.util.*</code>,
      <code translate="no" dir="ltr">java.io.*</code>, etc.) and unit test code (<code translate="no" dir="ltr">junit.framework.*</code>).
    </p>

<h2 id="java-library-rules" data-text="Java library rules" role="presentation"><span class="devsite-heading" role="heading" aria-level="2">Java library rules</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Java library rules" data-title="Copy link to this section: Java library rules" data-id="java-library-rules"></button></h2>

  <p>
    There are conventions for using Android's Java libraries and tools. In
    some cases, the convention has changed in important ways and older code
    might use a deprecated pattern or library. When working with such code,
    it's okay to continue the existing style. When creating new components
    however, never use deprecated libraries.
  </p>

<h2 id="java-style-rules" data-text="Java style rules" role="presentation"><span class="devsite-heading" role="heading" aria-level="2">Java style rules</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Java style rules" data-title="Copy link to this section: Java style rules" data-id="java-style-rules"></button></h2>

  <h3 id="use-javadoc-standard-comments" data-text="Use Javadoc standard comments" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Use Javadoc standard comments</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Use Javadoc standard comments" data-title="Copy link to this section: Use Javadoc standard comments" data-id="use-javadoc-standard-comments"></button></h3>

    <p>
      Every file should have a copyright statement at the top, followed by
      package and import statements (each block separated by a blank line), and
      finally the class or interface declaration. In the Javadoc comments,
      describe what the class or interface does.
    </p>
<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="com">/*<br>&nbsp;* Copyright 2022 The Android Open Source Project<br>&nbsp;*<br>&nbsp;* Licensed under the Apache License, Version 2.0 (the "License");<br>&nbsp;* you may not use this file except in compliance with the License.<br>&nbsp;* You may obtain a copy of the License at<br>&nbsp;*<br>&nbsp;* &nbsp; &nbsp; &nbsp;http://www.apache.org/licenses/LICENSE-2.0<br>&nbsp;*<br>&nbsp;* Unless required by applicable law or agreed to in writing, software<br>&nbsp;* distributed under the License is distributed on an "AS IS" BASIS,<br>&nbsp;* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.<br>&nbsp;* See the License for the specific language governing permissions and<br>&nbsp;* limitations under the License.<br>&nbsp;*/</span><span class="pln"><br><br></span><span class="kwd">package</span><span class="pln"> com</span><span class="pun">.</span><span class="pln">android</span><span class="pun">.</span><span class="kwd">internal</span><span class="pun">.</span><span class="pln">foo</span><span class="pun">;</span><span class="pln"><br><br></span><span class="kwd">import</span><span class="pln"> android</span><span class="pun">.</span><span class="pln">os</span><span class="pun">.</span><span class="typ">Blah</span><span class="pun">;</span><span class="pln"><br></span><span class="kwd">import</span><span class="pln"> android</span><span class="pun">.</span><span class="pln">view</span><span class="pun">.</span><span class="typ">Yada</span><span class="pun">;</span><span class="pln"><br><br></span><span class="kwd">import</span><span class="pln"> java</span><span class="pun">.</span><span class="pln">sql</span><span class="pun">.</span><span class="typ">ResultSet</span><span class="pun">;</span><span class="pln"><br></span><span class="kwd">import</span><span class="pln"> java</span><span class="pun">.</span><span class="pln">sql</span><span class="pun">.</span><span class="typ">SQLException</span><span class="pun">;</span><span class="pln"><br><br></span><span class="com">/**<br>&nbsp;* Does X and Y and provides an abstraction for Z.<br>&nbsp;*/</span><span class="pln"><br><br></span><span class="kwd">public</span><span class="pln"> </span><span class="kwd">class</span><span class="pln"> </span><span class="typ">Foo</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">...</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>

    <p>
      Every class and nontrivial public method that you write <em>must</em> contain
      a Javadoc comment with at least one sentence describing what the class
      or method does. This sentence should start with a third person
      descriptive verb.
    </p>

    <p><strong>Examples</strong></p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="com">/** Returns the correctly rounded positive square root of a double value. */</span><span class="pln"><br><br></span><span class="kwd">static</span><span class="pln"> </span><span class="kwd">double</span><span class="pln"> sqrt</span><span class="pun">(</span><span class="kwd">double</span><span class="pln"> a</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">...</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>

    <p>or</p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="com">/**<br>&nbsp;* Constructs a new String by converting the specified array of<br>&nbsp;* bytes using the platform's default character encoding.<br>&nbsp;*/</span><span class="pln"><br></span><span class="kwd">public</span><span class="pln"> </span><span class="typ">String</span><span class="pun">(</span><span class="kwd">byte</span><span class="pun">[]</span><span class="pln"> bytes</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">...</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>

    <p>
      You don't need to write Javadoc for trivial get and set methods such as
      <code translate="no" dir="ltr">setFoo()</code> if all your Javadoc would say is "sets Foo". If
      the method does something more complex (such as enforcing a constraint
      or has an important side effect), then you must document it. If it's not
      obvious what the property "Foo" means, you should document it.
    </p>

    <p>
      Every method you write, public or otherwise, would benefit from Javadoc.
      Public methods are part of an API and therefore require Javadoc. Android
      doesn't enforce a specific style for writing Javadoc
      comments, but you should follow the instructions in <a href="http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html" class="external">How to Write Doc Comments for the Javadoc Tool</a>.
    </p>

  <h3 id="write-short-methods" data-text="Write short methods" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Write short methods</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Write short methods" data-title="Copy link to this section: Write short methods" data-id="write-short-methods"></button></h3>

    <p>
      When feasible, keep methods small and focused. We recognize that long
      methods are sometimes appropriate, so no hard limit is placed on method
      length. If a method exceeds 40 lines or so, think about whether it can
      be broken up without harming the structure of the program.
    </p>

  <h3 id="define-fields-in-standard-places" data-text="     Define fields in standard places   " role="presentation"><span class="devsite-heading" role="heading" aria-level="3">
    Define fields in standard places
  </span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: 
    Define fields in standard places
  " data-title="Copy link to this section: 
    Define fields in standard places
  " data-id="define-fields-in-standard-places"></button></h3>

    <p>
      Define fields either at the top of the file or immediately before the
      methods that use them.
    </p>

  <h3 id="limit-variable-scope" data-text="Limit variable scope" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Limit variable scope</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Limit variable scope" data-title="Copy link to this section: Limit variable scope" data-id="limit-variable-scope"></button></h3>

    <p>
      Keep the scope of local variables to a minimum. This
      increases the readability and maintainability of your code and reduces the
      likelihood of error. Declare each variable in the innermost
      block that encloses all uses of the variable.
    </p>

    <p>
      Declare local variables at the point where they are first used.
      Nearly every local variable declaration should contain an initializer.
      If you don't yet have enough information to initialize a variable
      sensibly, postpone the declaration until you do.
    </p>

    <p>
      The exception is try-catch statements. If a variable is initialized with
      the return value of a method that throws a checked exception, it must be
      initialized inside a try block. If the value must be used outside of the
      try block, then it must be declared before the try block, where it
      can't yet be sensibly initialized:
    </p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="com">// Instantiate class cl, which represents some sort of Set</span><span class="pln"><br><br></span><span class="typ">Set</span><span class="pln"> s </span><span class="pun">=</span><span class="pln"> </span><span class="kwd">null</span><span class="pun">;</span><span class="pln"><br></span><span class="kwd">try</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; s </span><span class="pun">=</span><span class="pln"> </span><span class="pun">(</span><span class="typ">Set</span><span class="pun">)</span><span class="pln"> cl</span><span class="pun">.</span><span class="pln">newInstance</span><span class="pun">();</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"> </span><span class="kwd">catch</span><span class="pun">(</span><span class="typ">IllegalAccessException</span><span class="pln"> e</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">throw</span><span class="pln"> </span><span class="kwd">new</span><span class="pln"> </span><span class="typ">IllegalArgumentException</span><span class="pun">(</span><span class="pln">cl </span><span class="pun">+</span><span class="pln"> </span><span class="str">" not accessible"</span><span class="pun">);</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"> </span><span class="kwd">catch</span><span class="pun">(</span><span class="typ">InstantiationException</span><span class="pln"> e</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">throw</span><span class="pln"> </span><span class="kwd">new</span><span class="pln"> </span><span class="typ">IllegalArgumentException</span><span class="pun">(</span><span class="pln">cl </span><span class="pun">+</span><span class="pln"> </span><span class="str">" not instantiable"</span><span class="pun">);</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"><br><br></span><span class="com">// Exercise the set</span><span class="pln"><br>s</span><span class="pun">.</span><span class="pln">addAll</span><span class="pun">(</span><span class="typ">Arrays</span><span class="pun">.</span><span class="pln">asList</span><span class="pun">(</span><span class="pln">args</span><span class="pun">));</span><span class="pln"><br></span></pre></devsite-code>

    <p>
      However, you can even avoid this case by encapsulating the try-catch
      block in a method:
    </p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="typ">Set</span><span class="pln"> createSet</span><span class="pun">(</span><span class="typ">Class</span><span class="pln"> cl</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="com">// Instantiate class cl, which represents some sort of Set</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">try</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; </span><span class="kwd">return</span><span class="pln"> </span><span class="pun">(</span><span class="typ">Set</span><span class="pun">)</span><span class="pln"> cl</span><span class="pun">.</span><span class="pln">newInstance</span><span class="pun">();</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"> </span><span class="kwd">catch</span><span class="pun">(</span><span class="typ">IllegalAccessException</span><span class="pln"> e</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; </span><span class="kwd">throw</span><span class="pln"> </span><span class="kwd">new</span><span class="pln"> </span><span class="typ">IllegalArgumentException</span><span class="pun">(</span><span class="pln">cl </span><span class="pun">+</span><span class="pln"> </span><span class="str">" not accessible"</span><span class="pun">);</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"> </span><span class="kwd">catch</span><span class="pun">(</span><span class="typ">InstantiationException</span><span class="pln"> e</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; </span><span class="kwd">throw</span><span class="pln"> </span><span class="kwd">new</span><span class="pln"> </span><span class="typ">IllegalArgumentException</span><span class="pun">(</span><span class="pln">cl </span><span class="pun">+</span><span class="pln"> </span><span class="str">" not instantiable"</span><span class="pun">);</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"><br><br></span><span class="pun">...</span><span class="pln"><br><br></span><span class="com">// Exercise the set</span><span class="pln"><br></span><span class="typ">Set</span><span class="pln"> s </span><span class="pun">=</span><span class="pln"> createSet</span><span class="pun">(</span><span class="pln">cl</span><span class="pun">);</span><span class="pln"><br>s</span><span class="pun">.</span><span class="pln">addAll</span><span class="pun">(</span><span class="typ">Arrays</span><span class="pun">.</span><span class="pln">asList</span><span class="pun">(</span><span class="pln">args</span><span class="pun">));</span><span class="pln"><br></span></pre></devsite-code>

    <p>
      Declare loop variables in the for statement itself unless
      there's a compelling reason to do otherwise:
    </p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="kwd">for</span><span class="pln"> </span><span class="pun">(</span><span class="kwd">int</span><span class="pln"> i </span><span class="pun">=</span><span class="pln"> </span><span class="lit">0</span><span class="pun">;</span><span class="pln"> i </span><span class="pun">&lt;</span><span class="pln"> n</span><span class="pun">;</span><span class="pln"> i</span><span class="pun">++)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; doSomething</span><span class="pun">(</span><span class="pln">i</span><span class="pun">);</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>

    <p>and</p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="kwd">for</span><span class="pln"> </span><span class="pun">(</span><span class="typ">Iterator</span><span class="pln"> i </span><span class="pun">=</span><span class="pln"> c</span><span class="pun">.</span><span class="pln">iterator</span><span class="pun">();</span><span class="pln"> i</span><span class="pun">.</span><span class="pln">hasNext</span><span class="pun">();</span><span class="pln"> </span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; doSomethingElse</span><span class="pun">(</span><span class="pln">i</span><span class="pun">.</span><span class="kwd">next</span><span class="pun">());</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>

  <h3 id="order-import-statements" data-text="Order import statements" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Order import statements</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Order import statements" data-title="Copy link to this section: Order import statements" data-id="order-import-statements"></button></h3>

    <p>The ordering of import statements is:</p>

    <ol>
      <li>
        Android imports
      </li>
      <li>
        Imports from third parties (<code translate="no" dir="ltr">com</code>, <code translate="no" dir="ltr">junit</code>,
        <code translate="no" dir="ltr">net</code>, <code translate="no" dir="ltr">org</code>)
      </li>
      <li>
        <code translate="no" dir="ltr">java</code> and <code translate="no" dir="ltr">javax</code>
      </li>
    </ol>

    <p>To exactly match the IDE settings, the imports should be:</p>

    <ul>
      <li>
        Alphabetical within each grouping, with capital letters before lower
        case letters (for example, Z before a)
      </li>
      <li>
        Separated by a blank line between each major grouping
        (<code translate="no" dir="ltr">android</code>, <code translate="no" dir="ltr">com</code>, <code translate="no" dir="ltr">junit</code>,
        <code translate="no" dir="ltr">net</code>, <code translate="no" dir="ltr">org</code>, <code translate="no" dir="ltr">java</code>,
        <code translate="no" dir="ltr">javax</code>)
      </li>
    </ul>

    <p>
      Originally, there was no style requirement on the ordering, meaning IDEs
      were either always changing the ordering or IDE developers had to
      disable the automatic import management features and manually maintain
      the imports. This was deemed bad. When Java-style was asked, the
      preferred styles varied wildly and it came down to Android needing to
      simply "pick an ordering and be consistent." So we chose a style,
      updated the style guide, and made the IDEs obey it. We expect that as
      IDE users work on the code, imports in all packages will match this
      pattern without extra engineering effort.
    </p>

    <p>We chose this style such that:</p>

    <ul>
      <li>
        The imports that people want to look at first tend to be at the top
        (<code translate="no" dir="ltr">android</code>).
        </li>
      <li>
        The imports that people want to look at least tend to be at the bottom
        (<code translate="no" dir="ltr">java</code>).
      </li>
      <li>
        Humans can easily follow the style.
      </li>
      <li>
        IDEs can follow the style.
      </li>
    </ul>

    <p>
      Put static imports above all the other imports ordered the same way as
      regular imports.
    </p>

  <h3 id="use-spaces-for-indentation" data-text="Use spaces for indentation" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Use spaces for indentation</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Use spaces for indentation" data-title="Copy link to this section: Use spaces for indentation" data-id="use-spaces-for-indentation"></button></h3>

    <p>
      We use four (4) space indents for blocks and never tabs. When in doubt,
      be consistent with the surrounding code.
    </p>

    <p>
      We use eight (8) space indents for line wraps, including function calls
      and assignments.
    </p>

    <p><span class="compare-better">Recommended</span></p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="typ">Instrument</span><span class="pln"> i </span><span class="pun">=</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; someLongExpression</span><span class="pun">(</span><span class="pln">that</span><span class="pun">,</span><span class="pln"> wouldNotFit</span><span class="pun">,</span><span class="pln"> on</span><span class="pun">,</span><span class="pln"> one</span><span class="pun">,</span><span class="pln"> line</span><span class="pun">);</span><span class="pln"><br></span></pre></devsite-code>

    <p><span class="compare-worse">Not recommended</span></p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="typ">Instrument</span><span class="pln"> i </span><span class="pun">=</span><span class="pln"><br>&nbsp; &nbsp; someLongExpression</span><span class="pun">(</span><span class="pln">that</span><span class="pun">,</span><span class="pln"> wouldNotFit</span><span class="pun">,</span><span class="pln"> on</span><span class="pun">,</span><span class="pln"> one</span><span class="pun">,</span><span class="pln"> line</span><span class="pun">);</span><span class="pln"><br></span></pre></devsite-code>

  <h3 id="follow-field-naming-conventions" data-text="Follow field naming conventions" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Follow field naming conventions</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Follow field naming conventions" data-title="Copy link to this section: Follow field naming conventions" data-id="follow-field-naming-conventions"></button></h3>

    <ul>
      <li>
      Non-public, non-static field names start with <code translate="no" dir="ltr">m</code>.
    </li>
    <li>
      Static field names start with <code translate="no" dir="ltr">s</code>.
    </li>
    <li>
      Other fields start with a lower case letter.
    </li>
    <li>
      Public static final fields (constants) are <code translate="no" dir="ltr">ALL_CAPS_WITH_UNDERSCORES</code>.
    </li>
  </ul>

  <p>For example:</p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="kwd">public</span><span class="pln"> </span><span class="kwd">class</span><span class="pln"> </span><span class="typ">MyClass</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">public</span><span class="pln"> </span><span class="kwd">static</span><span class="pln"> </span><span class="kwd">final</span><span class="pln"> </span><span class="kwd">int</span><span class="pln"> SOME_CONSTANT </span><span class="pun">=</span><span class="pln"> </span><span class="lit">42</span><span class="pun">;</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">public</span><span class="pln"> </span><span class="kwd">int</span><span class="pln"> publicField</span><span class="pun">;</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">private</span><span class="pln"> </span><span class="kwd">static</span><span class="pln"> </span><span class="typ">MyClass</span><span class="pln"> sSingleton</span><span class="pun">;</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">int</span><span class="pln"> mPackagePrivate</span><span class="pun">;</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">private</span><span class="pln"> </span><span class="kwd">int</span><span class="pln"> mPrivate</span><span class="pun">;</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">protected</span><span class="pln"> </span><span class="kwd">int</span><span class="pln"> mProtected</span><span class="pun">;</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>

  <h3 id="use-standard-brace-style" data-text="Use standard brace style" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Use standard brace style</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Use standard brace style" data-title="Copy link to this section: Use standard brace style" data-id="use-standard-brace-style"></button></h3>

    <p>
      Put braces on the same line as the code before them, not on their own line:
    </p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="kwd">class</span><span class="pln"> </span><span class="typ">MyClass</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="kwd">int</span><span class="pln"> func</span><span class="pun">()</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; </span><span class="kwd">if</span><span class="pln"> </span><span class="pun">(</span><span class="pln">something</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; </span><span class="com">// ...</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"> </span><span class="kwd">else</span><span class="pln"> </span><span class="kwd">if</span><span class="pln"> </span><span class="pun">(</span><span class="pln">somethingElse</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; </span><span class="com">// ...</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"> </span><span class="kwd">else</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; </span><span class="com">// ...</span><span class="pln"><br>&nbsp; &nbsp; &nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="pun">}</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>

    <p>
      We require braces around the statements for a conditional. Exception: If
      the entire conditional (the condition and the body) fit on one line, you
      may (but are not obligated to) put it all on one line. For example, this
      is acceptable:
    </p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="kwd">if</span><span class="pln"> </span><span class="pun">(</span><span class="pln">condition</span><span class="pun">)</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; body</span><span class="pun">();</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>

    <p>and this is acceptable:</p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="kwd">if</span><span class="pln"> </span><span class="pun">(</span><span class="pln">condition</span><span class="pun">)</span><span class="pln"> body</span><span class="pun">();</span></pre></devsite-code>

    <p>but this is not acceptable:</p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="kwd">if</span><span class="pln"> </span><span class="pun">(</span><span class="pln">condition</span><span class="pun">)</span><span class="pln"><br>&nbsp; &nbsp; body</span><span class="pun">();</span><span class="pln"> &nbsp;</span><span class="com">// bad!</span><span class="pln"><br></span></pre></devsite-code>

  <h3 id="limit-line-length" data-text="Limit line length" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Limit line length</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Limit line length" data-title="Copy link to this section: Limit line length" data-id="limit-line-length"></button></h3>

    <p>
      Each line of text in your code should be at most 100 characters long.
      While much discussion has surrounded this rule, the decision remains
      that 100 characters is the maximum <em>with the following
      exceptions</em>:
    </p>

    <ul>
      <li>
        If a comment line contains an example command or a literal URL longer
        than 100 characters, that line may be longer than 100 characters for
        ease of cut and paste.
      </li>
      <li>
        Import lines can go over the limit because humans rarely see them
        (this also simplifies tool writing).
      </li>
    </ul>

  <h3 id="use-standard-java-annotations" data-text="Use standard Java annotations" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Use standard Java annotations</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Use standard Java annotations" data-title="Copy link to this section: Use standard Java annotations" data-id="use-standard-java-annotations"></button></h3>

    <p>
      Annotations should precede other modifiers for the same language
      element. Simple marker annotations (for example, <code translate="no" dir="ltr">@Override</code>) can be listed on the
      same line with the language element. If there are multiple annotations,
      or parameterized annotations, list them one-per-line in
      alphabetical order.
    </p>

    <p>
      Android standard practices for the three predefined annotations in Java
      are:
    </p>

    <ul>
      <li>
        Use the <code translate="no" dir="ltr">@Deprecated</code> annotation
        whenever the use of the annotated element is discouraged. If you use
        the <code translate="no" dir="ltr">@Deprecated</code> annotation, you must also have a <code translate="no" dir="ltr">@deprecated</code>
        Javadoc tag and it should name an alternate implementation. In addition,
        remember that a <code translate="no" dir="ltr">@Deprecated</code> method is <em>still supposed to work</em>.
        If you see old code that has a <code translate="no" dir="ltr">@deprecated</code> Javadoc tag, add the
        <code translate="no" dir="ltr">@Deprecated</code> annotation.
      </li>
      <li>
        Use the <code translate="no" dir="ltr">@Override</code> annotation whenever
        a method overrides the declaration or implementation from a
        superclass. For example, if you use the <code translate="no" dir="ltr">@inheritdocs</code> Javadoc tag, and
        derive from a class (not an interface), you must also annotate that
        the method overrides the parent class's method.
      </li>
      <li>
        Use the <code translate="no" dir="ltr">@SuppressWarnings</code> annotation
        only under circumstances where it's impossible to
        eliminate a warning. If a warning passes this "impossible to
        eliminate" test, the <code translate="no" dir="ltr">@SuppressWarnings</code> annotation <em>must</em> be
        used, to ensure that all warnings reflect actual problems in the
        code.

        <p>
          When a <code translate="no" dir="ltr">@SuppressWarnings</code> annotation is necessary, it must be
          prefixed with a <code translate="no" dir="ltr">TODO</code> comment that explains the "impossible to
          eliminate" condition. This normally identifies an offending class
          that has an awkward interface. For example:
        </p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="com">// TODO: The third-party class com.third.useful.Utility.rotate() needs generics</span><span class="pln"><br></span><span class="lit">@SuppressWarnings</span><span class="pun">(</span><span class="str">"generic-cast"</span><span class="pun">)</span><span class="pln"><br></span><span class="typ">List</span><span class="pun">&lt;</span><span class="typ">String</span><span class="pun">&gt;</span><span class="pln"> blix </span><span class="pun">=</span><span class="pln"> </span><span class="typ">Utility</span><span class="pun">.</span><span class="pln">rotate</span><span class="pun">(</span><span class="pln">blax</span><span class="pun">);</span><span class="pln"><br></span></pre></devsite-code>

        <p>
          When a <code translate="no" dir="ltr">@SuppressWarnings</code> annotation is required, refactor the code
          to isolate the software elements where the annotation
          applies.
        </p>
      </li>
    </ul>

  <h3 id="treat-acronyms-as-words" data-text="Treat acronyms as words" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Treat acronyms as words</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Treat acronyms as words" data-title="Copy link to this section: Treat acronyms as words" data-id="treat-acronyms-as-words"></button></h3>

    <p>
      Treat acronyms and abbreviations as words in naming variables, methods,
      and classes to make names more readable:
    </p>

    <div class="devsite-table-wrapper"><table>
      <thead>
        <tr>
          <th>Good</th>
          <th>Bad</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>XmlHttpRequest</td>
          <td>XMLHTTPRequest</td>
        </tr>
        <tr>
          <td>getCustomerId</td>
          <td>getCustomerID</td>
        </tr>
        <tr>
          <td>class Html</td>
          <td>class HTML</td>
        </tr>
        <tr>
          <td>String url</td>
          <td>String URL</td>
        </tr>
        <tr>
          <td>long id</td>
          <td>long ID</td>
        </tr>
      </tbody>
    </table></div>

    <p>
      As both the JDK and the Android code bases are inconsistent around
      acronyms, it's virtually impossible to be consistent with the
      surrounding code. Therefore, always treat acronyms as words.
    </p>

  <h3 id="use-todo-comments" data-text="Use TODO comments" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Use TODO comments</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Use TODO comments" data-title="Copy link to this section: Use TODO comments" data-id="use-todo-comments"></button></h3>

    <p>
      Use <code translate="no" dir="ltr">TODO</code> comments for code that is temporary, a short-term solution, or
      good enough but not perfect. These comments should include the string <code translate="no" dir="ltr">TODO</code> in all
      caps, followed by a colon:
    </p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="com">// TODO: Remove this code after the UrlTable2 has been checked in.</span><span class="pln"><br></span></pre></devsite-code>

    <p>and</p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="com">// TODO: Change this to use a flag instead of a constant.</span><span class="pln"><br></span></pre></devsite-code>

    <p>
      If your <code translate="no" dir="ltr">TODO</code> is of the form "At a future date do something" make sure
      that you either include a specific date ("Fix by November 2005") or
      a specific event ("Remove this code after all production mixers
      understand protocol V7.").
    </p>

  <h3 id="log-sparingly" data-text="Log sparingly" role="presentation"><span class="devsite-heading" role="heading" aria-level="3">Log sparingly</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Log sparingly" data-title="Copy link to this section: Log sparingly" data-id="log-sparingly"></button></h3>

    <p>
      While logging is necessary, it has a negative impact on
      performance and loses its usefulness if not kept reasonably
      terse. The logging facilities provide five different levels of logging:
    </p>

    <ul>
      <li>
        <code translate="no" dir="ltr">ERROR</code>: Use when something fatal has happened, that is,
        something will have user-visible consequences and won't be recoverable
        without deleting some data, uninstalling apps,
        wiping the data partitions, or reflashing the entire device (or worse).
        This level is always logged. Issues that justify some logging at the
        <code translate="no" dir="ltr">ERROR</code> level are good candidates to be reported to a
        statistics-gathering server.
      </li>
      <li>
        <code translate="no" dir="ltr">WARNING</code>: Use when something serious and unexpected
        happened, that is, something that will have user-visible consequences but
        is likely to be recoverable without data loss by performing some
        explicit action, ranging from waiting or restarting an app all the way
        to re-downloading a new version of an app or rebooting the
        device. This level is always logged. Issues that justify logging
        at the <code translate="no" dir="ltr">WARNING</code> level might also be considered for reporting to a
        statistics-gathering server.
      </li>
      <li>
        <code translate="no" dir="ltr">INFORMATIVE</code>: Use to note that something interesting
        happened, that is, when a situation is detected that is likely
        to have widespread impact, though isn't necessarily an error. Such a
        condition should only be logged by a module that believes
        that it's the most authoritative in that domain (to avoid duplicate
        logging by nonauthoritative components). This level is always logged.
      </li>
      <li>
        <code translate="no" dir="ltr">DEBUG</code>: Use to further note what's happening on the
        device that could be relevant to investigate and debug unexpected
        behaviors. Log only what's needed to gather enough
        information about what's going on with your component. If your debug
        logs are dominating the log, then you should use verbose
        logging.

        <p>
          This level is logged even on release builds, and is required
          to be surrounded by an <code translate="no" dir="ltr">if (LOCAL_LOG)</code> or <code translate="no" dir="ltr">if
          LOCAL_LOGD)</code> block, where <code translate="no" dir="ltr">LOCAL_LOG[D]</code> is defined
          in your class or subcomponent, so that there's a possibility
          to disable all such logging. Therefore, there must be no active logic
          in an <code translate="no" dir="ltr">if (LOCAL_LOG)</code> block. All the string building for
          the log also needs to be placed inside the
          <code translate="no" dir="ltr">if (LOCAL_LOG)</code> block. Don't refactor the logging call
          out into a method call if it's going to cause the
          string building to take place outside of the
          <code translate="no" dir="ltr">if (LOCAL_LOG)</code> block.
        </p>

        <p>
          There's some code that still says <code translate="no" dir="ltr">if (localLOGV)</code>. This
          is considered acceptable as well, although the name is nonstandard.
        </p>
      </li>
      <li>
        <code translate="no" dir="ltr">VERBOSE</code>: Use for everything else. This level is only
        logged on debug builds and should be surrounded by an
        <code translate="no" dir="ltr">if (LOCAL_LOGV)</code> block (or equivalent) so that it can be
        compiled out by default. Any string building is stripped out of
        release builds and needs to appear inside the
        <code translate="no" dir="ltr">if (LOCAL_LOGV)</code> block.
      </li>
    </ul>

    <h4 id="log-sparingly-notes" data-text="Notes" role="presentation"><span class="devsite-heading" role="heading" aria-level="4">Notes</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Notes" data-title="Copy link to this section: Notes" data-id="log-sparingly-notes"></button></h4>

      <ul>
        <li>
          Within a given module, other than at the <code translate="no" dir="ltr">VERBOSE</code> level, an error
          should only be reported once if possible. Within a single chain of
          function calls within a module, only the innermost function should
          return the error, and callers in the same module should only add
          some logging if that significantly helps to isolate the issue.
        </li>
        <li>
          In a chain of modules, other than at the <code translate="no" dir="ltr">VERBOSE</code> level, when a
          lower-level module detects invalid data coming from a higher-level
          module, the lower-level module should only log this situation to the
          <code translate="no" dir="ltr">DEBUG</code> log, and only if logging provides information that isn't
          otherwise available to the caller. Specifically, there's no need to
          log situations where an exception is thrown (the exception should
          contain all relevant information), or where the only information
          being logged is contained in an error code. This is especially
          important in the interaction between the framework and apps,
          and conditions caused by third-party apps that are properly
          handled by the framework shouldn't trigger logging higher than the
          <code translate="no" dir="ltr">DEBUG</code> level. The only situations that should trigger logging at the
          <code translate="no" dir="ltr">INFORMATIVE</code> level or higher is when a module or app detects
          an error at its own level or coming from a lower level.
        </li>
        <li>
          When a condition that would normally justify some logging is likely
          to occur many times, it can be a good idea to implement some
          rate-limiting mechanism to prevent overflowing the logs with many
          duplicate copies of the same (or very similar) information.
        </li>
        <li>
          Losses of network connectivity are considered common and are fully
          expected, and shouldn't be logged gratuitously. A loss of network
          connectivity that has consequences within an app should be logged at
          the <code translate="no" dir="ltr">DEBUG</code> or <code translate="no" dir="ltr">VERBOSE</code> level (depending on whether the
          consequences are serious enough and unexpected enough to be logged in a release
          build).
        </li>
        <li>
          Having a full file system on a file system that's accessible to or on
          behalf of third-party apps shouldn't be logged at a level
          higher than INFORMATIVE.
        </li>
        <li>
          Invalid data coming from any untrusted source (including any file on
          shared storage, or data coming through a network
          connection) is considered expected and shouldn't trigger any
          logging at a level higher than <code translate="no" dir="ltr">DEBUG</code> when it's detected to be
          invalid (and even then logging should be as limited as possible).
        </li>
        <li>
          When used on <code translate="no" dir="ltr">String</code> objects, the <code translate="no" dir="ltr">+</code> operator implicitly
          creates a <code translate="no" dir="ltr">StringBuilder</code> instance with the default
          buffer size (16 characters) and potentially other temporary <code translate="no" dir="ltr">String</code>
          objects. So explicitly creating <code translate="no" dir="ltr">StringBuilder</code> objects isn't more
          expensive than relying on the default <code translate="no" dir="ltr">+</code> operator (and can be a lot
          more efficient). Keep in mind that code that calls
          <code translate="no" dir="ltr">Log.v()</code> is compiled and executed on release builds,
          including building the strings, even if the logs aren't being read.
        </li>
        <li>
          Any logging that's meant to be read by other people and to be
          available in release builds should be terse without being cryptic,
          and should be understandable. This includes all logging
          up to the <code translate="no" dir="ltr">DEBUG</code> level.
        </li>
        <li>
          When possible, keep logging on a single line.
          Line lengths up to 80 or 100 characters are
          acceptable. Avoid lengths longer than about 130 or 160 characters
          (including the length of the tag) if possible.
        </li>
        <li>
          If logging reports successes, never use it at levels higher
          than <code translate="no" dir="ltr">VERBOSE</code>.
        </li>
        <li>
          If you're using temporary logging to diagnose an issue that's hard to
          reproduce, keep it at the <code translate="no" dir="ltr">DEBUG</code> or <code translate="no" dir="ltr">VERBOSE</code> level and
          enclose it with if blocks that allow for disabling it at
          compile time.
        </li>
        <li>
          Be careful about security leaks through the log. Avoid logging private
          information. In particular, avoid logging information about protected content.
          This is especially important when
          writing framework code as it's not easy to know in advance what will
          and won't be private information or protected content.
        </li>
        <li>
          Never use <code translate="no" dir="ltr">System.out.println()</code> (or <code translate="no" dir="ltr">printf()</code> for
          native code). <code translate="no" dir="ltr">System.out</code> and <code translate="no" dir="ltr">System.err</code> get
          redirected to <code translate="no" dir="ltr">/dev/null</code>, so your print statements have no
          visible effects. However, all the string building that happens for
          these calls still gets executed.
        </li>
        <li>
          <em>The golden rule of logging is that your logs may not
          unnecessarily push other logs out of the buffer, just as others may
          not push out yours.</em>
        </li>
      </ul>

<h2 id="javatests-style-rules" data-text="Javatests style rules" role="presentation"><span class="devsite-heading" role="heading" aria-level="2">Javatests style rules</span><button type="button" class="devsite-heading-link button-flat material-icons" aria-label="Copy link to this section: Javatests style rules" data-title="Copy link to this section: Javatests style rules" data-id="javatests-style-rules"></button></h2>

  <p>
    Follow test method naming conventions and use an underscore to separate
    what's being tested from the specific case being tested. This style makes
    it easier to see which cases are being tested. For example:
  </p>

<devsite-code data-copy-event-label=""><div class="devsite-code-buttons-container" role="group" aria-label="Action buttons"><button type="button" class="gc-analytics-event material-icons devsite-icon-code-dark devsite-toggle-dark" data-category="Site-Wide Custom Events" data-label="Dark Code Toggle" track-type="exampleCode" track-name="darkCodeToggle" aria-label="Dark code theme" data-title="Dark code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-code-light devsite-toggle-light" data-category="Site-Wide Custom Events" data-label="Light Code Toggle" track-type="exampleCode" track-name="lightCodeToggle" aria-label="Light code theme" data-title="Light code theme"></button><button type="button" class="gc-analytics-event material-icons devsite-icon-copy" data-category="Site-Wide Custom Events" data-label="Click To Copy" track-type="exampleCode" track-name="clickToCopy" aria-label="Copy code sample" data-title="Copy code sample"></button></div><pre class="" translate="no" dir="ltr" is-upgraded=""><span class="pln">testMethod_specificCase1 testMethod_specificCase2<br><br></span><span class="kwd">void</span><span class="pln"> testIsDistinguishable_protanopia</span><span class="pun">()</span><span class="pln"> </span><span class="pun">{</span><span class="pln"><br>&nbsp; &nbsp; </span><span class="typ">ColorMatcher</span><span class="pln"> colorMatcher </span><span class="pun">=</span><span class="pln"> </span><span class="kwd">new</span><span class="pln"> </span><span class="typ">ColorMatcher</span><span class="pun">(</span><span class="pln">PROTANOPIA</span><span class="pun">)</span><span class="pln"><br>&nbsp; &nbsp; assertFalse</span><span class="pun">(</span><span class="pln">colorMatcher</span><span class="pun">.</span><span class="pln">isDistinguishable</span><span class="pun">(</span><span class="typ">Color</span><span class="pun">.</span><span class="pln">RED</span><span class="pun">,</span><span class="pln"> </span><span class="typ">Color</span><span class="pun">.</span><span class="pln">BLACK</span><span class="pun">))</span><span class="pln"><br>&nbsp; &nbsp; assertTrue</span><span class="pun">(</span><span class="pln">colorMatcher</span><span class="pun">.</span><span class="pln">isDistinguishable</span><span class="pun">(</span><span class="typ">Color</span><span class="pun">.</span><span class="pln">X</span><span class="pun">,</span><span class="pln"> </span><span class="typ">Color</span><span class="pun">.</span><span class="pln">Y</span><span class="pun">))</span><span class="pln"><br></span><span class="pun">}</span><span class="pln"><br></span></pre></devsite-code>

  
    

    
      <devsite-hats-survey class="nocontent" hats-id="p92MLLB8a0gakU8RTPD0UnfTgV99" listnr-id="715571"></devsite-hats-survey>
    
  </div>

  

  
    
    
      
    
  
       
         
       
    
    
  

  
  
</article>





<devsite-notification>
</devsite-notification>


  
<div class="devsite-content-data">
  <template class="devsite-thumb-rating-down-categories">
  [{
      "type": "thumb-down",
      "id": "missingTheInformationINeed",
      "label":"Missing the information I need"
    },{
      "type": "thumb-down",
      "id": "tooComplicatedTooManySteps",
      "label":"Too complicated / too many steps"
    },{
      "type": "thumb-down",
      "id": "outOfDate",
      "label":"Out of date"
    },{
      "type": "thumb-down",
      "id": "samplesCodeIssue",
      "label":"Samples / code issue"
    },{
      "type": "thumb-down",
      "id": "otherDown",
      "label":"Other"
    }]
  </template>
  <template class="devsite-thumb-rating-up-categories">
  [{
      "type": "thumb-up",
      "id": "easyToUnderstand",
      "label":"Easy to understand"
    },{
      "type": "thumb-up",
      "id": "solvedMyProblem",
      "label":"Solved my problem"
    },{
      "type": "thumb-up",
      "id": "otherUp",
      "label":"Other"
    }]
  </template>
  
    
    
    <template class="devsite-thumb-rating-feedback">
      <devsite-feedback position="thumb-rating" project-name="Android Open Source Project" product-id="715571" bucket="Default" context="SAC feedback link" version="t-devsite-webserver-20220317-r01-rc00.442355608449958865" data-label="Send Feedback Button" track-type="feedback" track-name="sendFeedbackLink" track-metadata-position="thumb-rating" project-icon="https://www.gstatic.com/devrel-devsite/prod/ved68c5b45247708d39b942409c0b0cad28e05b5ea44da81f3513279ef6e829a1/androidsource/images/touchicon-180.png" feedback-type="thumb-rating">

  <button>
  
    Need to tell us more?
  
  </button>
</devsite-feedback>
    </template>
  
</div>
            
          </devsite-content>
        </main>
        
        
        
        <devsite-panel style="height: auto;"></devsite-panel>
      </section></section>
    <devsite-sitemask></devsite-sitemask>
    <devsite-snackbar style="bottom: 0px;">
</devsite-snackbar>
    <devsite-tooltip></devsite-tooltip>
    <devsite-heading-link></devsite-heading-link>
    <devsite-analytics analytics-iframe=""><script type="application/json" analytics="">[{"dimensions": {"dimension4": "Android Open Source Project", "dimension1": "Signed out", "dimension6": "en", "dimension3": false, "dimension9": false, "dimension5": "en"}, "gaid": "UA-45455297-1", "metrics": {"ratings_count": "metric2", "ratings_value": "metric1"}}]</script><script type="application/json" gtm="">{"parameters": {"freeTrialEligibleUser": "True", "internalUser": "False", "language": {"machineTranslated": "False", "requested": "en", "served": "en"}, "pageType": "article", "projectName": "Android Open Source Project", "signedIn": "False", "tenant": "androidsource", "recommendations": {"sourcePage": "", "sourceType": 0, "sourceRank": 0, "sourceIdenticalDescriptions": 0, "sourceTitleWords": 0, "sourceDescriptionWords": 0, "experiment": ""}}, "tags": []}</script><iframe src="aosp-code-style_files/analytics-iframe.html"></iframe></devsite-analytics>
    
      <devsite-badger></devsite-badger>
    
    
    <script nonce="">
  
  (function(d,e,v,s,i,t,E){d['GoogleDevelopersObject']=i;
    t=e.createElement(v);t.async=1;t.src=s;E=e.getElementsByTagName(v)[0];
    E.parentNode.insertBefore(t,E);})(window, document, 'script',
    'https://www.gstatic.com/devrel-devsite/prod/ved68c5b45247708d39b942409c0b0cad28e05b5ea44da81f3513279ef6e829a1/androidsource/js/app_loader.js', '[7,"en",null,"/js/devsite_app_module.js","https://www.gstatic.com/devrel-devsite/prod/ved68c5b45247708d39b942409c0b0cad28e05b5ea44da81f3513279ef6e829a1","https://www.gstatic.com/devrel-devsite/prod/ved68c5b45247708d39b942409c0b0cad28e05b5ea44da81f3513279ef6e829a1/androidsource","https://androidsource-dot-devsite-v2-prod.appspot.com",null,null,["/_pwa/androidsource/manifest.json","https://www.gstatic.com/devrel-devsite/prod/ved68c5b45247708d39b942409c0b0cad28e05b5ea44da81f3513279ef6e829a1/images/video-placeholder.svg","https://www.gstatic.com/devrel-devsite/prod/ved68c5b45247708d39b942409c0b0cad28e05b5ea44da81f3513279ef6e829a1/androidsource/images/favicon.png","https://www.gstatic.com/devrel-devsite/prod/ved68c5b45247708d39b942409c0b0cad28e05b5ea44da81f3513279ef6e829a1/androidsource/images/lockup.svg","https://fonts.googleapis.com/css?family=Roboto:300,400,400italic,500,500italic,700,700italic|Roboto+Mono:400,500,700&display=swap"],1,null,[1,6,8,12,14,17,18,21,25,40,50,63,70,75,76,80,87,91,92,93,97,98,100,101,102,103,104,105,107,108,109,110,111,112,113,115,116,117,118,120,122,123,124,125,126,127,128,129,130,131,132,133,134,135,136,138,140,141,144,147,148,149,150,151,152,153,154,155,156,157,158,159,161,163,164,165,168,169,170,173,179,182,186],"AIzaSyAP-jjEJBzmIyKR4F-3XITp8yM9T1gEEI8","AIzaSyB6xiKGDR5O3Ak2okS4rLkauxGUG7XP0hg","source.android.com","AIzaSyAQk0fBONSGUqCNznf6Krs82Ap1-NV6J4o","AIzaSyCCxcqdrZ_7QMeLCRY20bh_SXdAYqy70KY"]')
  
</script>
    <devsite-a11y-announce aria-live="assertive" aria-atomic="true">The new page has loaded.</devsite-a11y-announce>
  
<iframe id="apiproxy3028c3f042a077355edd26c58ff88894498565960.368801053" name="apiproxy3028c3f042a077355edd26c58ff88894498565960.368801053" style="width: 1px; height: 1px; position: absolute; top: -100px; display: none;" src="aosp-code-style_files/proxy.html" tabindex="-1" aria-hidden="true"></iframe></body></html>