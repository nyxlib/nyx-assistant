<!--suppress HtmlUnknownAttribute -->
<script setup>
/*--------------------------------------------------------------------------------------------------------------------*/

import {ref, watchEffect} from 'vue';

import draggable from 'vuedraggable';

import * as uuid from 'uuid';

/*--------------------------------------------------------------------------------------------------------------------*/
/* VARIABLES                                                                                                          */
/*--------------------------------------------------------------------------------------------------------------------*/

const props = defineProps({
    type: {
        type: String,
        required: true,
    },
    defs: {
        type: Object,
        required: true,
    },
});

/*--------------------------------------------------------------------------------------------------------------------*/

const sortedDefs = ref([]);

watchEffect(() => {

    sortedDefs.value = Object.values(props.defs).sort((a, b) => a.rank - b.rank);
});

/*--------------------------------------------------------------------------------------------------------------------*/
/* FUNCTIONS                                                                                                          */
/*--------------------------------------------------------------------------------------------------------------------*/

const onDragEnd = () => {

    for(let i = 0; i < sortedDefs.value.length; i++)
    {
        const addon = sortedDefs.value[i];

        props.defs[addon.id].rank = i;
    }
};

/*--------------------------------------------------------------------------------------------------------------------*/

const defAppend = () => {

    const id = `def:${uuid.v4()}`;

    const rank = Date.now();

    props.defs[id] = {
        id: id,
        rank: rank,
        name: '',
        label: '',
        value: null,
        format: '%f',
        min: 0,
        max: 0,
        step: 0,
        blobFormat: '',
        blobSize: 0,
        callback: false,
    };
};

/*--------------------------------------------------------------------------------------------------------------------*/

const defRm = (def) => {

    delete props.defs[def.id];
};

/*--------------------------------------------------------------------------------------------------------------------*/
</script>

<template>

    <!-- *********************************************************************************************************** -->

    <div class="card shadow-sm">
        <div class="card-header d-block">
            <i class="bi bi-code"></i>
            Properties
            [
            <button class="btn-xs btn-solid theme-primary" type="button" @click="defAppend">
                <i class="bi bi-plus-lg"></i>
                Add property
            </button>
            ]
        </div>
        <div class="card-body">

            <!-- *************************************************************************************************** -->

            <div class="table-responsive">
                <table class="table table-sm table-striped mb-0">

                    <!-- ******************************************************************************************* -->

                    <thead>
                        <tr>
                            <th class="text-center" style="width: 105px;">
                                Tools
                            </th>
                            <th class="text-center" style="width: auto;">
                                Def
                            </th>
                        </tr>
                    </thead>

                    <!-- ******************************************************************************************* -->

                    <draggable tag="tbody" handle=".drag-handle" item-key="id" v-model="sortedDefs" @end="onDragEnd">
                        <template #item="{element: def}">
                            <tr :key="def.id">
                                <td class="text-center">
                                    <i class="bi bi-list drag-handle" style="cursor: grab;"></i>
                                    <button class="btn-sm btn-link" type="button" @click="defRm(def)">
                                        <i class="bi bi-trash2 fg-danger"></i>
                                    </button>
                                </td>
                                <td class="text-start">
                                    <div class="form-group gap-3">

                                        <!--************************************************************************ -->

                                        <div class="row gy-3">
                                            <div class="md:col-6">

                                                <div class="row gy-2">
                                                    <label class="col-form-label sm:col-3 py-1" :for="`D18B255D_${def.id}`">Name</label>
                                                    <div class="sm:col-9">
                                                        <input class="form-control form-control-sm" type="text" pattern="[a-zA-Z_][a-zA-Z0-9_]*" required="required" :id="`D18B255D_${def.id}`" v-model.trim="def.name" />
                                                    </div>
                                                </div>

                                            </div>
                                            <div class="md:col-6">

                                                <div class="row gy-2">
                                                    <label class="col-form-label sm:col-3 py-1" :for="`FB921875_${def.id}`">Label<sup class="fg-secondary">opt</sup></label>
                                                    <div class="sm:col-9">
                                                        <input class="form-control form-control-sm" type="text" :id="`FB921875_${def.id}`" v-model.trim="def.label" />
                                                    </div>
                                                </div>

                                            </div>
                                        </div>

                                        <!--************************************************************************ -->

                                        <div class="row gy-3">
                                            <div class="md:col-6">

                                                <div class="row gy-2" v-if="!['blob', 'stream'].includes(type)">
                                                    <label class="col-form-label sm:col-3 py-1" :for="`C12596CE_${def.id}`">Value</label>
                                                    <div class="sm:col-9">

                                                        <input class="form-control form-control-sm" type="text" required="required" :id="`C12596CE_${def.id}`" v-model.trim="def.value" v-if="type === 'number'" />

                                                        <input class="form-control form-control-sm" type="text" xxxxxxxx="xxxxxxxx" :id="`C12596CE_${def.id}`" v-model.trim="def.value" v-if="type === 'text'" />

                                                        <select class="form-control form-control-sm" :id="`C12596CE_${def.id}`" v-model="def.value" v-if="type === 'light'">
                                                            <option value="NYX_STATE_IDLE">Idle</option>
                                                            <option value="NYX_STATE_OK">Ok</option>
                                                            <option value="NYX_STATE_BUSY">Busy</option>
                                                            <option value="NYX_STATE_ALERT">Alert</option>
                                                        </select>

                                                        <select class="form-control form-control-sm" :id="`C12596CE_${def.id}`" v-model="def.value" v-if="type === 'switch'">
                                                            <option value="NYX_ONOFF_ON">On</option>
                                                            <option value="NYX_ONOFF_OFF">Off</option>
                                                        </select>

                                                    </div>
                                                </div>

                                            </div>
                                            <div class="md:col-6">

                                                <div class="row gy-2" v-if="type === 'number'">
                                                    <label class="col-form-label sm:col-3 py-1" :for="`A5704230_${def.id}`">Format</label>
                                                    <div class="sm:col-9">
                                                        <input class="form-control form-control-sm" type="text" required="required" :id="`A5704230_${def.id}`" v-model.trim="def.format" />
                                                    </div>
                                                </div>

                                            </div>
                                        </div>

                                        <!--************************************************************************ -->

                                        <div class="row gy-3" v-if="type === 'number'">
                                            <div class="md:col-6 form-group">

                                                <div class="row gy-2">
                                                    <label class="col-form-label sm:col-3 py-1" :for="`D18B255D_${def.id}`">Min</label>
                                                    <div class="sm:col-9">
                                                        <input class="form-control form-control-sm" type="text" required="required" :id="`D18B255D_${def.id}`" v-model.number="def.min" />
                                                    </div>
                                                </div>

                                                <div class="row gy-2">
                                                    <label class="col-form-label sm:col-3 py-1" :for="`F340D803_${def.id}`">Max</label>
                                                    <div class="sm:col-9">
                                                        <input class="form-control form-control-sm" type="text" required="required" :id="`F340D803_${def.id}`" v-model.number="def.max" />
                                                    </div>
                                                </div>

                                                <div class="row gy-2">
                                                    <label class="col-form-label sm:col-3 py-1" :for="`CF0F2894_${def.id}`">Step</label>
                                                    <div class="sm:col-9">
                                                        <input class="form-control form-control-sm" type="text" required="required" :id="`CF0F2894_${def.id}`" v-model.number="def.step" />
                                                    </div>
                                                </div>

                                            </div>
                                        </div>

                                        <!--************************************************************************ -->

                                        <div class="row gy-3" v-if="type === 'blob'">
                                            <div class="md:col-6">

                                                <div class="row gy-2">
                                                    <label class="col-form-label sm:col-3 py-1" :for="`ECF6D0D6_${def.id}`">Format</label>
                                                    <div class="sm:col-9">
                                                        <input class="form-control form-control-sm" type="text" required="required" :id="`ECF6D0D6_${def.id}`" v-model.trim="def.blobFormat" />
                                                    </div>
                                                </div>

                                            </div>
                                            <div class="md:col-6">

                                                <div class="row gy-2">
                                                    <label class="col-form-label sm:col-3 py-1" :for="`C7D94FF3_${def.id}`">Size</label>
                                                    <div class="sm:col-9">
                                                        <input class="form-control form-control-sm" type="number" readonly="readonly" :id="`C7D94FF3_${def.id}`" v-model.number="def.blobSize" />
                                                    </div>
                                                </div>

                                            </div>
                                        </div>

                                        <!--************************************************************************ -->

                                        <div class="form-field">
                                            <div class="switch">
                                                <input type="checkbox" role="switch" :disabled="type === 'stream'" :true-value="true" :false-value="false" :id="`FBB508E4_${def.id}`" v-model="def.callback" />
                                            </div>
                                            <label :for="`FBB508E4_${def.id}`">Implement callback</label>
                                        </div>

                                        <!--************************************************************************ -->

                                    </div>
                                </td>
                            </tr>
                        </template>
                    </draggable>

                    <!-- ******************************************************************************************* -->

                </table>
            </div>

            <!-- *************************************************************************************************** -->

        </div>
    </div>

    <!-- *********************************************************************************************************** -->

</template>
