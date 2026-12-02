<!--suppress HtmlUnknownTag, HtmlUnknownAttribute, JSUnresolvedReference, VueUnrecognizedDirective -->
<script setup>
/*--------------------------------------------------------------------------------------------------------------------*/

import {inject, reactive, onMounted, onBeforeUnmount} from 'vue';

import Multiselect from '@vueform/multiselect';

import {Tooltip} from 'bootstrap';

/*--------------------------------------------------------------------------------------------------------------------*/

import DeviceTable from '../tables/DeviceTable.vue';
import DeviceDescr from '../descrs/DeviceDescr.vue';

/*--------------------------------------------------------------------------------------------------------------------*/
/* VARIABLES                                                                                                          */
/*--------------------------------------------------------------------------------------------------------------------*/

const configStore = inject('addon').configStore();

/*--------------------------------------------------------------------------------------------------------------------*/

const dialog = inject('dialog');
const addon = inject('addon');

/*--------------------------------------------------------------------------------------------------------------------*/

const runtime = addon.runtime();

/*--------------------------------------------------------------------------------------------------------------------*/

const props = defineProps({
    theme: {
        type: String,
        default: 'light',
    },
    globals: {
        type: Object,
        required: true,
    },
    changed: {
        type: Boolean,
        required: true,
    },
    path: {
        type: String,
        default: '',
    }
});

/*--------------------------------------------------------------------------------------------------------------------*/

const state = reactive({
    boards: [],
});

/*--------------------------------------------------------------------------------------------------------------------*/

let tooltipInstance = null;

/*--------------------------------------------------------------------------------------------------------------------*/
/* FUNCTIONS                                                                                                          */
/*--------------------------------------------------------------------------------------------------------------------*/

const getPath = (filename) => {

    const lastSlashIndex = filename.lastIndexOf('/');

    return lastSlashIndex > 0 ? filename.substring(0, lastSlashIndex) : lastSlashIndex === 0 ? '/' : '.';
};

/*--------------------------------------------------------------------------------------------------------------------*/

const generate = (override = null) => {

    if(props.path)
    {
        /*------------------------------------------------------------------------------------------------------------*/

        const args = ['--output', getPath(props.path), props.path];

        if(override === 'override-cmake') {
            args.push('--override-cmake');
        }

        if(override === 'override-main') {
            args.push('--override-main');
        }

        if(override === 'override-device') {
            args.push('--override-device');
        }

        if(override === 'override-project') {
            args.push('--override-project');
        }

        /*------------------------------------------------------------------------------------------------------------*/

        dialog.lock();

        runtime.exec(configStore.globals.nyx_assistant.nyx_gen_path || 'nyx-gen', args).then((result) => {

            if(result.code === 0)
            {
                dialog.success(result.stdout);

                dialog.unlock();
            }
            else
            {
                dialog.error(result.stderr);

                dialog.unlock();
            }

        }).catch((e) => {

            dialog.error(e);

            dialog.unlock();
        });

        /*------------------------------------------------------------------------------------------------------------*/
    }
};

/*--------------------------------------------------------------------------------------------------------------------*/
/* INITIALIZATION                                                                                                     */
/*--------------------------------------------------------------------------------------------------------------------*/

onMounted(() => {

    /*----------------------------------------------------------------------------------------------------------------*/

    dialog.lock();

    runtime.fetch('https://addons.nyxlib.org/api/platformio/boards/', {method: 'GET'}).then((response) => {

        response.json().then((result) => {

            if(Object.prototype.toString.call(result) === '[object Object]')
            {
                state.boards = result.map((board) => ({
                    value: `${board.platform}|${board.id}|${board.ram}`,
                    label: board.name,
                }));

                dialog.unlock();
            }
            else
            {
                state.boards = [];

                dialog.unlock();
                dialog.error('Cannot fetch boards list.');
            }

        }).catch((e) => {

            state.boards = [];

            dialog.unlock();
            dialog.error('Cannot fetch boards list.');
        });

    }).catch((e) => {

        state.boards = [];

        dialog.unlock();
        dialog.error('Cannot fetch boards list.');
    });

    /*----------------------------------------------------------------------------------------------------------------*/

    tooltipInstance = new Tooltip(document.querySelector('#E4760D6D'), {
        title: 'Select target here',
        trigger: 'manual',
        offset: [0, -18],
    });

    tooltipInstance.show();

    /*----------------------------------------------------------------------------------------------------------------*/
});

/*--------------------------------------------------------------------------------------------------------------------*/

onBeforeUnmount(() => {

    tooltipInstance?.dispose();
});

/*--------------------------------------------------------------------------------------------------------------------*/
</script>

<template>

    <!-- *********************************************************************************************************** -->

    <nav-tabs>

        <!-- ******************************************************************************************************* -->

        <tab-pane title="Node" icon="hdd-network" @show="() => tooltipInstance?.show()" @hide="() => tooltipInstance?.hide()">

            <div class="row g-5">
                <div class="md:col-6 d-flex flex-column gap-5">

                    <!-- ******************************************************************************************* -->

                    <div class="card shadow-sm" id="E4760D6D">
                        <select class="card-header form-control border-0 border-bottom" v-model="globals.mode">
                            <option value="posix-c">Node for C on POSIX systems</option>
                            <option value="posix-c++">Node for C++ on POSIX systems</option>
                            <option value="python">Node for Python</option>
                            <option value="gnuradio">Node for GNU Radio</option>
                            <option value="arduino-wifi">Node for Arduino board - WiFi version</option>
                            <option value="arduino-ethernet">Node for Arduino board - Ethernet version</option>
                        </select>
                        <div class="card-body">

                            <!-- *********************************************************************************** -->

                            <div class="row gy-3">
                                <div class="md:col-6">

                                    <div class="form-field">
                                        <label class="form-label" for="F7F2361C">Node name</label>
                                        <input class="form-control form-control-sm" type="text" placeholder="Node name" pattern="[a-zA-Z_][a-zA-Z0-9_]*" required="required" id="F7F2361C" v-model.trim="globals.nodeName" />
                                    </div>

                                </div>
                                <div class="md:col-6">

                                    <div class="form-field">
                                        <label class="form-label" for="A75F14A0">Node timeout [ms]</label>
                                        <input class="form-control form-control-sm" type="number" min="1" step="1" placeholder="Node timeout" required="required" id="A75F14A0" v-model.number="globals.nodeTimeout" />
                                    </div>

                                </div>
                            </div>

                            <!-- *********************************************************************************** -->

                            <div class="row gy-3">
                                <div class="md:col-6 form-group">

                                    <div class="form-field" :hidden="!['posix-c', 'posix-c++', 'python', 'gnuradio'].includes(globals.mode)">
                                        <div class="switch">
                                            <input type="checkbox" role="switch" :true-value="true" :false-value="false" id="A313C013" v-model="globals.hardcoded" />
                                        </div>
                                        <label for="A313C013">Hardcoded configuration</label>
                                    </div>

                                    <div class="form-field" :hidden="globals.mode !== 'arduino-wifi'">
                                        <label class="form-label" for="EFCECA87">WiFi SSID</label>
                                        <input class="form-control form-control-sm" type="text" placeholder="WiFi SSID" required="required" autocomplete="username" id="EFCECA87" v-model.trim="globals.wifiSSID" />
                                    </div>

                                    <div class="form-field" :hidden="globals.mode !== 'arduino-ethernet'">
                                        <label class="form-label" for="F6C2CDF9">Ethernet controller</label>
                                        <select class="form-control form-control-sm" id="F6C2CDF9" v-model="globals.ethernetController">
                                            <option value="w5500">W5500</option>
                                        </select>
                                    </div>

                                </div>
                                <div class="md:col-6 form-group">

                                    <div class="form-field" :hidden="!['posix-c', 'posix-c++', 'python', 'gnuradio'].includes(globals.mode)">
                                        <div class="switch">
                                            <input type="checkbox" role="switch" :true-value="true" :false-value="false" id="FAD1B43F" v-model="globals.static" />
                                        </div>
                                        <label for="FAD1B43F">Statically-linked executable</label>
                                    </div>

                                    <div class="form-field" :hidden="globals.mode !== 'arduino-wifi'">
                                        <label class="form-label" for="E87BBCE3">WiFi password</label>
                                        <input class="form-control form-control-sm" type="text" placeholder="WiFi password" required="required" v-password-toggle id="E87BBCE3" v-model.trim="globals.wifiPassword" />
                                    </div>

                                    <div class="form-field" :hidden="globals.mode !== 'arduino-ethernet'">
                                        <label class="form-label" for="EAEEA67C">Ethernet CS pin</label>
                                        <input class="form-control form-control-sm" type="number" min="0" placeholder="Ethernet CS pin" required="required" id="EAEEA67C" v-model.number="globals.ethernetCSPin" />
                                    </div>

                                </div>
                            </div>

                            <!-- *********************************************************************************** -->

                            <div class="row gy-3">
                                <div class="md:col-6">

                                    <div class="form-field" :hidden="!['arduino-wifi', 'arduino-ethernet'].includes(globals.mode)">
                                        <label class="form-label" for="F0C0396D">PlatformIO board</label>
                                        <multiselect
                                            mode="single"
                                            :can-clear="true"
                                            :searchable="true"
                                            :create-option="true"
                                            :close-on-select="true"
                                            :options="state.boards"
                                            id="F0C0396D"
                                            v-model="globals.board"
                                        />
                                    </div>

                                </div>
                                <div class="md:col-6">

                                    <div class="form-field">

                                        <label class="form-label" for="B6BD1084">Generate</label>

                                        <div class="input-group input-group-sm w-100" v-if="runtime.isDesktop">

                                            <!-- ******************************************************************* -->

                                            <input class="form-control" type="text" :value="path" placeholder="-- untitled --" readonly="readonly" id="B6BD1084" />

                                            <!-- ******************************************************************* -->

                                            <div class="btn-group btn-group-sm">

                                                <!-- *************************************************************** -->

                                                <button class="btn-outline theme-success" type="button" :disabled="!globals.nodeName || changed || !path" style="border-radius: 0 !important;" @click="generate()">
                                                    <i class="bi bi-tornado"></i> Generate
                                                </button>

                                                <!-- *************************************************************** -->

                                                <button class="btn-outline theme-success" type="button" data-bs-toggle="menu" aria-expanded="false">
                                                    <i class="bi bi-chevron-down" aria-hidden="true"></i>
                                                    <span class="visually-hidden">Toggle Menu</span>
                                                </button>

                                                <div class="menu">
                                                    <button class="menu-item" type="button" :disabled="!globals.nodeName || changed || !path" @click="generate('override-cmake')">
                                                        <i class="bi bi-exclamation-triangle fg-danger"></i> Override CMake
                                                    </button>
                                                    <button class="menu-item" type="button" :disabled="!globals.nodeName || changed || !path" @click="generate('override-main')">
                                                        <i class="bi bi-exclamation-triangle fg-danger"></i> Override main.c
                                                    </button>
                                                    <button class="menu-item" type="button" :disabled="!globals.nodeName || changed || !path" @click="generate('override-device')">
                                                        <i class="bi bi-exclamation-triangle fg-danger"></i> Override devices
                                                    </button>
                                                    <button class="menu-item" type="button" :disabled="!globals.nodeName || changed || !path" @click="generate('override-project')">
                                                        <i class="bi bi-exclamation-triangle fg-danger"></i> Override project
                                                    </button>
                                                </div>

                                                <!-- *************************************************************** -->

                                            </div>

                                            <!-- ******************************************************************* -->

                                        </div>

                                        <div class="form-text" v-else>
                                            <i class="bi bi-download"></i> <a href="https://nyxlib.org/installation/" target="_blank">Download Nyx Lab desktop.</a>
                                        </div>

                                    </div>

                                </div>
                            </div>

                            <!-- *********************************************************************************** -->

                        </div>
                    </div>

                    <!-- ******************************************************************************************* -->

                    <div class="card shadow-sm">
                        <div class="card-header d-block">
                            Connectivity
                        </div>
                        <div class="card-body">

                            <!-- *********************************************************************************** -->

                            <div class="row gy-3">
                                <div class="md:col-4">

                                    <div class="form-field">
                                        <div class="switch">
                                            <input type="checkbox" role="switch" :true-value="true" :false-value="false" id="DE177D55" v-model="globals.enableMQTT" />
                                        </div>
                                        <label for="DE177D55">Enable MQTT</label>
                                    </div>

                                </div>
                                <div class="md:col-8 form-group">

                                    <div class="form-field">
                                        <label class="form-label" for="F23468E8">URL</label>
                                        <input class="form-control form-control-sm" type="text" placeholder="e.g. mqtt://localhost:1883" required="required" :disabled="!globals.enableMQTT" id="F23468E8" v-model.trim="globals.mqttURL" />
                                    </div>

                                    <div class="row gy-3">
                                        <div class="md:col-6">
                                            <div class="form-field">
                                                <label class="form-label" for="C8A2E5EB">Username<sup class="fg-secondary">opt</sup></label>
                                                <input class="form-control form-control-sm" type="text" placeholder="Username" :disabled="!globals.enableMQTT" autocomplete="username" id="C8A2E5EB" v-model.trim="globals.mqttUsername" />
                                            </div>
                                        </div>
                                        <div class="md:col-6">
                                            <div class="form-field">
                                                <label class="form-label" for="CC00EA1C">Password<sup class="fg-secondary">opt</sup></label>
                                                <input class="form-control form-control-sm" type="text" placeholder="Password" :disabled="!globals.enableMQTT" v-password-toggle id="CC00EA1C" v-model.trim="globals.mqttPassword" />
                                            </div>
                                        </div>
                                    </div>

                                </div>
                            </div>

                            <!-- *********************************************************************************** -->

                            <div class="row gy-3">
                                <div class="md:col-4">

                                    <div class="form-field">
                                        <div class="switch">
                                            <input type="checkbox" role="switch" :true-value="true" :false-value="false" id="D7EAB517" v-model="globals.enableNSS" />
                                        </div>
                                        <label for="D7EAB517">Enable Streaming</label>
                                    </div>

                                </div>
                                <div class="md:col-8">

                                    <div class="form-field">
                                        <label class="form-label" for="D197DB2C">URL</label>
                                        <input class="form-control form-control-sm" type="text" placeholder="e.g. tcp://localhost:8888" required="required" :disabled="!globals.enableNSS" id="D197DB2C" v-model.trim="globals.nssURL" />
                                    </div>

                                </div>
                            </div>

                            <!-- *********************************************************************************** -->

                            <div class="row gy-3">
                                <div class="md:col-4">

                                    <div class="form-field">
                                        <div class="switch">
                                            <input type="checkbox" role="switch" :true-value="true" :false-value="false" id="A925CE04" v-model="globals.enableINDI" />
                                        </div>
                                        <label for="A925CE04">Enable INDI compat.</label>
                                    </div>

                                </div>
                                <div class="md:col-8">

                                    <div class="form-field">
                                        <label class="form-label" for="B6FB4EA2">URL</label>
                                        <input class="form-control form-control-sm" type="text" placeholder="e.g. tcp://0.0.0.0:7625" required="required" :disabled="!globals.enableINDI" id="B6FB4EA2" v-model.trim="globals.indiURL" />
                                    </div>

                                </div>
                            </div>

                            <!-- *********************************************************************************** -->

                        </div>
                    </div>

                    <!-- ******************************************************************************************* -->

                </div>
                <div class="md:col-6">

                    <!-- ******************************************************************************************* -->

                    <device-table :devices="globals.devices" />

                    <!-- ******************************************************************************************* -->

                </div>
            </div>

        </tab-pane>

        <!-- ******************************************************************************************************* -->

        <tab-pane :title="device.name || 'noname'" icon="cpu" :rank="device.rank" v-for="device in Object.values(props.globals.devices)" :key="`${device.id}-${device.rank}`">

            <device-descr :theme="theme" :mode="globals.mode" :device="device" />

        </tab-pane>

        <!-- ******************************************************************************************************* -->

    </nav-tabs>

    <!-- *********************************************************************************************************** -->

</template>
