<!DOCTYPE html>
<!--[if IE]><![endif]-->
<html>

  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
    <title>Class CommonRegexs
   </title>
    <meta name="viewport" content="width=device-width">
    <meta name="title" content="Class CommonRegexs
   ">
    <meta name="generator" content="docfx 2.43.1.0">

  </head>
  <body data-spy="scroll" data-target="#affix" data-offset="120">
    <div id="wrapper">
      <header>

        <nav id="autocollapse" class="navbar navbar-inverse ng-scope" role="navigation">
          <div class="container">
            <div class="navbar-header">
              <button type="button" class="navbar-toggle" data-toggle="collapse" data-target="#navbar">
                <span class="sr-only">Toggle navigation</span>
                <span class="icon-bar"></span>
                <span class="icon-bar"></span>
                <span class="icon-bar"></span>
              </button>

              [
                ![](../logo.svg)
              ](../index.html)
            </div>
            <div class="collapse navbar-collapse" id="navbar">
              <form class="navbar-form navbar-right" role="search" id="search">
                <div class="form-group">
                  <input type="text" class="form-control" id="search-query" placeholder="Search" autocomplete="off">
                </div>
              </form>
            </div>
          </div>
        </nav>

        <div class="subnav navbar navbar-default">
          <div class="container hide-when-search" id="breadcrumb">

*
          </div>
        </div>
      </header>
      <div role="main" class="container body-content hide-when-search">

        <div class="sidenav hide-when-search">
          [Show / Hide Table of Contents](#sidetoggle)
          <div class="sidetoggle collapse" id="sidetoggle">
            <div id="sidetoc"></div>
          </div>
        </div>
        <div class="article row grid-right">
          <div class="col-md-10">
            <article class="content wrap" id="_content" data-uid="KeMengUtils.RegexHelper.CommonRegexs">

# Class CommonRegexs

  <div class="markdown level0 summary"></div>
  <div class="markdown level0 conceptual"></div>
  <div class="inheritance">

##### Inheritance

    <div class="level0"><span class="xref">System.Object</span></div>
    <div class="level1"><span class="xref">CommonRegexs</span></div>
  </div>
  <div class="inheritedMembers">

##### Inherited Members

    <div>
      <span class="xref">System.Object.Equals(System.Object)</span>
    </div>
    <div>
      <span class="xref">System.Object.Equals(System.Object, System.Object)</span>
    </div>
    <div>
      <span class="xref">System.Object.GetHashCode()</span>
    </div>
    <div>
      <span class="xref">System.Object.GetType()</span>
    </div>
    <div>
      <span class="xref">System.Object.MemberwiseClone()</span>
    </div>
    <div>
      <span class="xref">System.Object.ReferenceEquals(System.Object, System.Object)</span>
    </div>
    <div>
      <span class="xref">System.Object.ToString()</span>
    </div>
  </div>

###### **Namespace**: [KeMengUtils.RegexHelper](KeMengUtils.RegexHelper.html)

###### **Assembly**: KeMengUtils.dll

##### Syntax

  <div class="codewrapper">

    public static class CommonRegexs`</pre>
      </div>

    ### Methods

      <a id="KeMengUtils_RegexHelper_CommonRegexs_AtLeastMNumber_" data-uid="KeMengUtils.RegexHelper.CommonRegexs.AtLeastMNumber*"></a>

    #### AtLeastMNumber(Int32)

      <div class="markdown level1 summary">

    全部都是数字，且字符个数至少为m

    </div>
      <div class="markdown level1 conceptual"></div>

    ##### Declaration

      <div class="codewrapper">
        <pre>`public static Regex AtLeastMNumber(int m)`</pre>
      </div>

    ##### Parameters

      <table class="table table-bordered table-striped table-condensed">
        <thead>
          <tr>
            <th>Type</th>
            <th>Name</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><span class="xref">System.Int32</span></td>
            <td><span class="parametername">m</span></td>
            <td>

    字符个数

    </td>
          </tr>
        </tbody>
      </table>

    ##### Returns

      <table class="table table-bordered table-striped table-condensed">
        <thead>
          <tr>
            <th>Type</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><span class="xref">System.Text.RegularExpressions.Regex</span></td>
            <td></td>
          </tr>
        </tbody>
      </table>

      <a id="KeMengUtils_RegexHelper_CommonRegexs_OnlyMNumber_" data-uid="KeMengUtils.RegexHelper.CommonRegexs.OnlyMNumber*"></a>

    #### OnlyMNumber(Int32)

      <div class="markdown level1 summary">

    全部都是数字，且字符个数为m

    </div>
      <div class="markdown level1 conceptual"></div>

    ##### Declaration

      <div class="codewrapper">
        <pre>`public static Regex OnlyMNumber(int m)`</pre>
      </div>

    ##### Parameters

      <table class="table table-bordered table-striped table-condensed">
        <thead>
          <tr>
            <th>Type</th>
            <th>Name</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><span class="xref">System.Int32</span></td>
            <td><span class="parametername">m</span></td>
            <td>

    字符个数

    </td>
          </tr>
        </tbody>
      </table>

    ##### Returns

      <table class="table table-bordered table-striped table-condensed">
        <thead>
          <tr>
            <th>Type</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><span class="xref">System.Text.RegularExpressions.Regex</span></td>
            <td></td>
          </tr>
        </tbody>
      </table>

      <a id="KeMengUtils_RegexHelper_CommonRegexs_OnlyNumber_" data-uid="KeMengUtils.RegexHelper.CommonRegexs.OnlyNumber*"></a>

    #### OnlyNumber()

      <div class="markdown level1 summary">

    全部都是数字

    </div>
      <div class="markdown level1 conceptual"></div>

    ##### Declaration

      <div class="codewrapper">
        <pre>`public static Regex OnlyNumber()`</pre>
      </div>

    ##### Returns

      <table class="table table-bordered table-striped table-condensed">
        <thead>
          <tr>
            <th>Type</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><span class="xref">System.Text.RegularExpressions.Regex</span></td>
            <td></td>
          </tr>
        </tbody>
      </table>

      <a id="KeMengUtils_RegexHelper_CommonRegexs_OnlyNumberBetweenMN_" data-uid="KeMengUtils.RegexHelper.CommonRegexs.OnlyNumberBetweenMN*"></a>

    #### OnlyNumberBetweenMN(Int32, Int32)

      <div class="markdown level1 summary">

    全部都是数字，且字符个数为m-n

    </div>
      <div class="markdown level1 conceptual"></div>

    ##### Declaration

      <div class="codewrapper">
        <pre>`public static Regex OnlyNumberBetweenMN(int m, int n)

  </div>

##### Parameters

  <table class="table table-bordered table-striped table-condensed">
    <thead>
      <tr>
        <th>Type</th>
        <th>Name</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><span class="xref">System.Int32</span></td>
        <td><span class="parametername">m</span></td>
        <td>

最少的字符个数

</td>
      </tr>
      <tr>
        <td><span class="xref">System.Int32</span></td>
        <td><span class="parametername">n</span></td>
        <td>

最多的字符个数

</td>
      </tr>
    </tbody>
  </table>

##### Returns

  <table class="table table-bordered table-striped table-condensed">
    <thead>
      <tr>
        <th>Type</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><span class="xref">System.Text.RegularExpressions.Regex</span></td>
        <td></td>
      </tr>
    </tbody>
  </table>
</article>
          </div>

          <div class="hidden-sm col-md-2" role="complementary">
            <div class="sideaffix">
              <div class="contribution">

              </div>
              <nav class="bs-docs-sidebar hidden-print hidden-xs hidden-sm affix" id="affix">
              <!-- <p>[Back to top](#top)<p> -->
              </nav>
            </div>
          </div>
        </div>
      </div>

      <footer>
        <div class="grad-bottom"></div>
        <div class="footer">
          <div class="container">
            <span class="pull-right">
              [Back to top](#top)
            </span>

            <span>Generated by **DocFX**</span>
          </div>
        </div>
      </footer>
    </div>
   
  </body>
</html>