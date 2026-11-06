<template>
<div ref="designer" style="position: absolute; left: 0; right: 0; top: 0; bottom: 0"></div>
</template>

<script>
import { DxReportDesigner } from 'devexpress-reporting/dx-reportdesigner';

export default {
    name: "ReportDesignerComponent",
    mounted() {
        const reportUrl = "TestReport";
        const designerRef = this.$refs.designer;
        const requestOptions = {
            host: "http://localhost:5000/",
            getDesignerModelAction: "DXXRD/GetDesignerModel"
        };
        const designer = new DxReportDesigner(designerRef, {
            reportUrl,
            requestOptions
        });
        this.designer = designer;
        designer.render();
    },
    beforeUnmount() {
        this.designer.dispose();
    }
};
</script>