Although the name is rather ambiguous, the [XQUERY-MODULE property is used only by the PROCESS-TASK](https://github.com/marklogic/corb2/wiki/CORB-Stages#process). Typically, it's used to transform data or generate a report. Below is an example of an XQUERY-MODULE that generates a report.

    xquery version "1.0-ml";
    import module namespace l-app-policy = "http://www.marklogic.com/ps/lib/l-app-policy" 
      at "/lib/l-app-policy.xqy";
      
    declare namespace pb = "http://persistence.base.organization.gov";
    declare namespace p = "http://persistence.ffe.organization.gov";
    declare namespace b = "http://base.persistence.base.organization.gov";
    declare variable $URI as xs:string external;  (: The value for this variable is passed in by CORB :)

    let $doc := fn:doc($uri)
    let $origAppId := $doc/p:financialPlanPolicy/p:originatingFinancialPlanIdentifier/text()
    let $version := $doc/p:financialPlanPolicy/b:versionInformation/pb:versionNumber/text()  
    let $ptn := $doc/p:financialPlanPolicy/p:policyTrackingNumber/text()
    let $creationDate := fn:tokenize($doc/p:financialPlanPolicy/p:financialPlanPolicyCreationDateTime, "-")[1]
    let $app := 
      if ($creationDate eq "2014") then 
        l-app-policy:getLinkedApplicationVersionFromPolicy($doc/p:financialPlanPolicy) 
      else ()
    for $appMember in $app/p:applicationMember   
    let $recordedFinancialAdviseUsage :=
      $appMember/p:recordedFinancialAdviseUsage/p:definingFinancialUseType/pb:referenceTypeCode/text()
    let $missingDate := 
      if (fn:not($appMember/p:hedgeFundAccount/p:lastInvestmentDate) or 
          fn:empty($appMember/ p:hedgeFundAccount/p:lastInvestmentDate /text())) then 
        fn:true() 
      else 
        fn:false()
    (: Note the string returned to CORB has two values separated by a comma 
     : which is then written to file by the ExportToFileTask 
     :) 
    return 
      if ($recordedFinancialAdviseUsage eq "1" and $missingDate) then 
        fn:concat( $origAppId, ",", $ptn) 
      else ()
