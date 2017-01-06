# Methods
* getSeqId(context, siteId):number
* getInvCount(context, siteId, seqId):number
* include(context, opOrSiteId, opt_seqId, opt_invCount):void
* exclude(context, opOrSiteId, opt_seqId):void
* clone(context):cljs.core.Context
* includes(context1, context2):boolean
* equals(context1, context2):boolean
* isParallelTo(context1, context2):boolean
* subtract(context1, context2):cljs.core.ContextDiff