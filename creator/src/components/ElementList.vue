<!-- @format -->

<script setup>
import { computed, nextTick, ref, watch } from "vue";
import { useQuestStore } from "../stores/questStore";
import { useDragReorder } from "../composables/useDragReorder";
import ElementEditor from "./ElementEditor.vue";
import JsonPreview from "./JsonPreview.vue";
import ValidationBanner from "./ValidationBanner.vue";
import ExportPanel from "./ExportPanel.vue";
import DefinitionSettings from "./DefinitionSettings.vue";
import FeaturePresetsEditor from "./FeaturePresetsEditor.vue";
import CustomIconsEditor from "./CustomIconsEditor.vue";
import icons from "../assets/icons.json";
import { elementPresetLibrary } from "../assets/questTemplates";

const store = useQuestStore();
const addElementButton = ref(null);
const minifyJson = ref(false);
const elementButtons = ref([]);
const questTreeButtons = ref({});
const expandedElements = ref(new Set());
const elements = computed(() => store.definition.elements);
const selectedIndex = computed(() => store.selectedElementIndex);
const selectedQuestIndex = computed(() => store.selectedQuestIndex);
const reorderAnnouncement = ref("");

const {
    draggingIndex,
    overIndex,
    overBefore,
    startDrag,
    handleDragOver,
    handleDragLeave,
    handleDrop,
    endDrag,
} = useDragReorder((fromIndex, toIndex) =>
    (() => {
        moveExpandedIndex(fromIndex, toIndex);
        store.moveElementTo(fromIndex, toIndex);
        reorderAnnouncement.value = `Element moved to position ${toIndex + 1} of ${elements.value.length}.`;
        focusElement(toIndex);
    })()
);

const questDragElementIndex = ref(null);

const {
    draggingIndex: draggingQuestIndex,
    overIndex: overQuestIndex,
    overBefore: overQuestBefore,
    startDrag: startQuestDragRaw,
    handleDragOver: handleQuestDragOver,
    handleDragLeave: handleQuestDragLeave,
    handleDrop: handleQuestDrop,
    endDrag: endQuestDrag,
} = useDragReorder((fromIndex, toIndex) => {
    if (questDragElementIndex.value != null) {
        store.moveQuestTo(questDragElementIndex.value, fromIndex, toIndex);
        const questCount =
            elements.value[questDragElementIndex.value]?.quests.length ?? 0;
        reorderAnnouncement.value = `Quest moved to position ${toIndex + 1} of ${questCount}.`;
        focusQuestTreeItem(questDragElementIndex.value, toIndex);
    }
});

function startQuestDrag(elementIndex, questIndex, event) {
    questDragElementIndex.value = elementIndex;
    startQuestDragRaw(questIndex, event);
    event.stopPropagation();
}

function dragOverQuest(elementIndex, questIndex, event) {
    if (draggingQuestIndex.value == null) {
        return;
    }

    event.stopPropagation();
    if (questDragElementIndex.value !== elementIndex) {
        handleQuestDragLeave(event);
        return;
    }

    event.preventDefault();
    handleQuestDragOver(questIndex, event);
}

function dropQuest(elementIndex, questIndex, event) {
    if (draggingQuestIndex.value == null) {
        return;
    }

    event.stopPropagation();
    if (questDragElementIndex.value !== elementIndex) {
        handleQuestDragLeave(event);
        return;
    }

    event.preventDefault();
    handleQuestDrop(questIndex, event);
}

function dragLeaveQuest(event) {
    if (draggingQuestIndex.value == null) {
        return;
    }

    event.stopPropagation();
    handleQuestDragLeave(event);
}

function endQuestDragHandler(event) {
    endQuestDrag();
    questDragElementIndex.value = null;
    event.stopPropagation();
}

function iconUrl(name) {
    if (!name) return null;
    return (
        icons.find((icon) => icon.name === name)?.url ??
        store.definition["custom-icons"]?.find(
            (icon) => icon.name === name && icon.type === "quest"
        )?.url ??
        null
    );
}

function setElementButtonRef(element, index) {
    if (element) {
        elementButtons.value[index] = element;
        return;
    }

    delete elementButtons.value[index];
}

function setQuestTreeButtonRef(element, elementIndex, questIndex) {
    const key = `${elementIndex}-${questIndex}`;
    if (element) {
        questTreeButtons.value[key] = element;
        return;
    }

    delete questTreeButtons.value[key];
}

function focusElement(index) {
    nextTick(() => {
        if (index == null) {
            addElementButton.value?.focus();
            return;
        }

        elementButtons.value[index]?.focus();
    });
}

function focusQuestTreeItem(elementIndex, questIndex) {
    nextTick(() => {
        questTreeButtons.value[`${elementIndex}-${questIndex}`]?.focus();
    });
}

function isExpanded(index) {
    return expandedElements.value.has(index);
}

function toggleElementExpanded(index) {
    const nextExpanded = new Set(expandedElements.value);
    if (nextExpanded.has(index)) {
        nextExpanded.delete(index);
    } else {
        nextExpanded.add(index);
    }
    expandedElements.value = nextExpanded;
}

function ensureExpanded(index) {
    const nextExpanded = new Set(expandedElements.value);
    nextExpanded.add(index);
    expandedElements.value = nextExpanded;
}

function shiftExpandedAfterRemove(index) {
    const nextExpanded = new Set();

    expandedElements.value.forEach((expandedIndex) => {
        if (expandedIndex < index) {
            nextExpanded.add(expandedIndex);
        } else if (expandedIndex > index) {
            nextExpanded.add(expandedIndex - 1);
        }
    });

    expandedElements.value = nextExpanded;
}

function shiftExpandedAfterInsert(index) {
    const nextExpanded = new Set();

    expandedElements.value.forEach((expandedIndex) => {
        nextExpanded.add(
            expandedIndex >= index ? expandedIndex + 1 : expandedIndex
        );
    });

    expandedElements.value = nextExpanded;
}

function moveExpandedIndex(fromIndex, toIndex) {
    if (fromIndex === toIndex) {
        return;
    }

    const nextExpanded = new Set();

    expandedElements.value.forEach((expandedIndex) => {
        if (expandedIndex === fromIndex) {
            nextExpanded.add(toIndex);
        } else if (
            fromIndex < toIndex &&
            expandedIndex > fromIndex &&
            expandedIndex <= toIndex
        ) {
            nextExpanded.add(expandedIndex - 1);
        } else if (
            fromIndex > toIndex &&
            expandedIndex >= toIndex &&
            expandedIndex < fromIndex
        ) {
            nextExpanded.add(expandedIndex + 1);
        } else {
            nextExpanded.add(expandedIndex);
        }
    });

    expandedElements.value = nextExpanded;
}

function select(index) {
    store.selectElement(index);
}

function selectQuestFromTree(elementIndex, questIndex) {
    ensureExpanded(elementIndex);
    store.selectElement(elementIndex);
    store.selectQuest(questIndex);
    focusQuestTreeItem(elementIndex, questIndex);
}

function addElement() {
    store.addElement();
    focusElement(store.selectedElementIndex);
}

function duplicateElement(index) {
    shiftExpandedAfterInsert(index + 1);
    store.duplicateElement(index);
    ensureExpanded(index + 1);
    focusElement(index + 1);
}

function applyElementPreset(preset) {
    if (selectedIndex.value == null) {
        return;
    }

    store.applyElementPreset(selectedIndex.value, preset);
}

function removeElement(index) {
    shiftExpandedAfterRemove(index);
    store.removeElement(index);
    focusElement(store.selectedElementIndex);
}

function moveElementUp(index) {
    if (index === 0) {
        return;
    }

    moveExpandedIndex(index, index - 1);
    store.moveElementUp(index);
    focusElement(index - 1);
}

function moveElementDown(index) {
    if (index >= elements.value.length - 1) {
        return;
    }

    moveExpandedIndex(index, index + 1);
    store.moveElementDown(index);
    focusElement(index + 1);
}

watch(
    [selectedIndex, selectedQuestIndex],
    ([elementIndex, questIndex]) => {
        if (elementIndex != null && questIndex != null) {
            ensureExpanded(elementIndex);
        }
    },
    { immediate: true }
);
</script>

<template>
    <div class="creator-workspace">
        <div class="visually-hidden" aria-live="polite">
            {{ reorderAnnouncement }}
        </div>
        <aside class="creator-sidebar creator-surface-card">
            <div
                class="creator-sidebar-header d-flex justify-content-center align-items-center position-relative"
            >
                <span class="fw-semibold small text-uppercase text-muted"
                    >Elements</span
                >
                <div class="creator-card-info-wrap">
                    <button
                        type="button"
                        class="creator-card-info-btn"
                        aria-label="About the Elements panel: Elements represent the types of map features you are collecting data on (e.g. Sidewalk, Curb Ramp). Add quests to each element to define the survey questions shown to field data collectors."
                    >
                        <svg
                            aria-hidden="true"
                            viewBox="0 0 16 16"
                            width="15"
                            height="15"
                            fill="currentColor"
                        >
                            <path
                                d="M16 8A8 8 0 1 1 0 8a8 8 0 0 1 16 0zM8 4a.905.905 0 0 0-.9.995l.35 3.507a.552.552 0 0 0 1.1 0l.35-3.507A.905.905 0 0 0 8 4zm.002 6a1 1 0 1 0 0 2 1 1 0 0 0 0-2z"
                            />
                        </svg>
                    </button>
                    <div role="tooltip" class="creator-card-tooltip">
                        Elements represent types of map features you are
                        collecting data on (e.g. Sidewalk, Curb Ramp). Add
                        quests to each element to define the survey questions
                        shown to field data collectors.
                    </div>
                </div>
            </div>

            <div class="creator-sidebar-scroll">
                <ul
                    class="list-unstyled mb-0 d-grid gap-2"
                    aria-label="Elements"
                >
                    <li
                        v-for="(el, i) in elements"
                        :key="el"
                        class="creator-tree-item"
                        :class="{
                            'creator-dragging': draggingIndex === i,
                            'creator-drag-over': overIndex === i,
                            'creator-drag-over-before':
                                overIndex === i && overBefore,
                            'creator-drag-over-after':
                                overIndex === i && !overBefore,
                        }"
                        @dragover="handleDragOver(i, $event)"
                        @dragleave="handleDragLeave($event)"
                        @drop="handleDrop(i, $event)"
                    >
                        <div class="creator-tree-row">
                            <span
                                class="creator-drag-handle"
                                aria-hidden="true"
                                title="Drag to reorder"
                                draggable="true"
                                @dragstart.stop="startDrag(i, $event)"
                                @dragend.stop="endDrag"
                            >
                                <svg
                                    viewBox="0 0 16 16"
                                    width="14"
                                    height="14"
                                    fill="currentColor"
                                >
                                    <circle cx="5" cy="3" r="1.5" />
                                    <circle cx="11" cy="3" r="1.5" />
                                    <circle cx="5" cy="8" r="1.5" />
                                    <circle cx="11" cy="8" r="1.5" />
                                    <circle cx="5" cy="13" r="1.5" />
                                    <circle cx="11" cy="13" r="1.5" />
                                </svg>
                            </span>
                            <button
                                v-if="el.quests.length > 0"
                                type="button"
                                class="creator-tree-toggle"
                                :aria-expanded="isExpanded(i)"
                                :aria-controls="`element-quests-${i}`"
                                :aria-label="`${isExpanded(i) ? 'Collapse' : 'Expand'} quests for ${el.element_type || 'this element'}`"
                                @click.stop="toggleElementExpanded(i)"
                            >
                                <svg
                                    v-if="isExpanded(i)"
                                    aria-hidden="true"
                                    class="creator-line-icon"
                                    viewBox="0 0 24 24"
                                    width="14"
                                    height="14"
                                    fill="none"
                                >
                                    <path d="m6 9 6 6 6-6" />
                                </svg>
                                <svg
                                    v-else
                                    aria-hidden="true"
                                    class="creator-line-icon"
                                    viewBox="0 0 24 24"
                                    width="14"
                                    height="14"
                                    fill="none"
                                >
                                    <path d="m9 18 6-6-6-6" />
                                </svg>
                            </button>
                            <span
                                v-else
                                class="creator-tree-toggle creator-tree-toggle-placeholder"
                                aria-hidden="true"
                            ></span>

                            <button
                                :ref="
                                    (element) => setElementButtonRef(element, i)
                                "
                                type="button"
                                class="element-list-button d-flex align-items-center gap-2 py-2 px-2"
                                :class="{ active: selectedIndex === i }"
                                @click="select(i)"
                            >
                                <span
                                    class="creator-tree-icon-shell"
                                    aria-hidden="true"
                                >
                                    <img
                                        v-if="iconUrl(el.element_type_icon)"
                                        :src="iconUrl(el.element_type_icon)"
                                        alt=""
                                        width="24"
                                        height="24"
                                        class="creator-tree-icon-art"
                                    />
                                    <span
                                        v-else
                                        class="creator-tree-icon-placeholder"
                                    ></span>
                                </span>

                                <span
                                    class="flex-grow-1 text-truncate text-start small fw-semibold"
                                >
                                    {{ el.element_type || "(unnamed)" }}
                                </span>
                                <span
                                    class="badge text-bg-secondary rounded-pill flex-shrink-0"
                                    :aria-label="`${el.quests.length} quests`"
                                >
                                    {{ el.quests.length }}
                                </span>
                            </button>
                        </div>

                        <ul
                            v-if="isExpanded(i)"
                            :id="`element-quests-${i}`"
                            class="list-unstyled quest-tree-list"
                        >
                            <li
                                v-for="(quest, questIndex) in el.quests"
                                :key="quest"
                                class="quest-tree-list-item"
                                :class="{
                                    'creator-dragging':
                                        questDragElementIndex === i &&
                                        draggingQuestIndex === questIndex,
                                    'creator-drag-over':
                                        questDragElementIndex === i &&
                                        overQuestIndex === questIndex,
                                    'creator-drag-over-before':
                                        questDragElementIndex === i &&
                                        overQuestIndex === questIndex &&
                                        overQuestBefore,
                                    'creator-drag-over-after':
                                        questDragElementIndex === i &&
                                        overQuestIndex === questIndex &&
                                        !overQuestBefore,
                                }"
                                @dragover="dragOverQuest(i, questIndex, $event)"
                                @dragleave="dragLeaveQuest($event)"
                                @drop="dropQuest(i, questIndex, $event)"
                            >
                                <span
                                    class="creator-drag-handle"
                                    aria-hidden="true"
                                    title="Drag to reorder"
                                    draggable="true"
                                    @dragstart.stop="
                                        startQuestDrag(i, questIndex, $event)
                                    "
                                    @dragend.stop="endQuestDragHandler($event)"
                                >
                                    <svg
                                        viewBox="0 0 16 16"
                                        width="12"
                                        height="12"
                                        fill="currentColor"
                                    >
                                        <circle cx="5" cy="3" r="1.5" />
                                        <circle cx="11" cy="3" r="1.5" />
                                        <circle cx="5" cy="8" r="1.5" />
                                        <circle cx="11" cy="8" r="1.5" />
                                        <circle cx="5" cy="13" r="1.5" />
                                        <circle cx="11" cy="13" r="1.5" />
                                    </svg>
                                </span>
                                <button
                                    :ref="
                                        (element) =>
                                            setQuestTreeButtonRef(
                                                element,
                                                i,
                                                questIndex
                                            )
                                    "
                                    type="button"
                                    class="quest-tree-button"
                                    :class="{
                                        active:
                                            selectedIndex === i &&
                                            selectedQuestIndex === questIndex,
                                    }"
                                    @click="selectQuestFromTree(i, questIndex)"
                                >
                                    <span class="small text-muted flex-shrink-0"
                                        >#{{ quest.quest_id }}</span
                                    >
                                    <span class="text-truncate flex-grow-1">
                                        {{
                                            quest.quest_title ||
                                            "(untitled quest)"
                                        }}
                                    </span>
                                </button>
                            </li>

                            <li
                                v-if="el.quests.length === 0"
                                class="small text-muted fst-italic px-2 py-1"
                            >
                                No quests yet.
                            </li>
                        </ul>
                    </li>

                    <li
                        v-if="elements.length === 0"
                        class="small text-muted fst-italic text-center py-4"
                    >
                        No elements yet.
                    </li>
                </ul>
            </div>

            <div class="creator-sidebar-footer">
                <button
                    ref="addElementButton"
                    id="add-element-button"
                    type="button"
                    class="btn btn-sm btn-primary creator-add-button w-100"
                    @click="addElement"
                    aria-label="Add element"
                >
                    <span class="creator-button-plus" aria-hidden="true"
                        ><svg
                            aria-hidden="true"
                            class="creator-line-icon"
                            viewBox="0 0 24 24"
                            width="14"
                            height="14"
                            fill="none"
                        >
                            <path d="M12 5v14" />
                            <path d="M5 12h14" /></svg
                    ></span>
                    <span>Add Element</span>
                </button>
            </div>
        </aside>

        <section class="creator-main">
            <div class="creator-main-layout">
                <section class="creator-editor-pane">
                    <div class="creator-definition-tools">
                        <DefinitionSettings />
                        <FeaturePresetsEditor />
                        <CustomIconsEditor />
                    </div>
                    <div class="card creator-surface-card creator-panel-card">
                        <div
                            class="card-header d-flex justify-content-center align-items-center position-relative"
                        >
                            <span
                                class="fw-semibold small text-uppercase text-muted"
                                >Editor</span
                            >
                            <div class="creator-card-info-wrap">
                                <button
                                    type="button"
                                    class="creator-card-info-btn"
                                    aria-label="About the Editor panel: Select or add elements and quests to build your quest definition. Each element represents a map feature type, and each quest is a question shown to data collectors."
                                >
                                    <svg
                                        aria-hidden="true"
                                        viewBox="0 0 16 16"
                                        width="15"
                                        height="15"
                                        fill="currentColor"
                                    >
                                        <path
                                            d="M16 8A8 8 0 1 1 0 8a8 8 0 0 1 16 0zM8 4a.905.905 0 0 0-.9.995l.35 3.507a.552.552 0 0 0 1.1 0l.35-3.507A.905.905 0 0 0 8 4zm.002 6a1 1 0 1 0 0 2 1 1 0 0 0 0-2z"
                                        />
                                    </svg>
                                </button>
                                <div
                                    role="tooltip"
                                    class="creator-card-tooltip"
                                >
                                    Select or add elements and quests to build
                                    your quest definition. Each element
                                    represents a map feature type, and each
                                    quest is a question shown to data
                                    collectors.
                                </div>
                            </div>
                        </div>
                        <div class="card-body">
                            <template
                                v-if="
                                    selectedIndex !== null &&
                                    elements[selectedIndex]
                                "
                            >
                                <h2 class="h5 mb-0 fw-semibold">
                                    Element {{ selectedIndex + 1 }}
                                    <span
                                        v-if="
                                            elements[selectedIndex].element_type
                                        "
                                        class="text-muted fw-normal"
                                    >
                                        -
                                        {{
                                            elements[selectedIndex].element_type
                                        }}
                                    </span>
                                </h2>

                                <div
                                    class="d-flex gap-2 flex-wrap creator-editor-actions mt-3"
                                >
                                    <div class="dropdown">
                                        <button
                                            type="button"
                                            class="btn btn-sm btn-outline-primary dropdown-toggle creator-toolbar-button creator-preset-button"
                                            data-bs-toggle="dropdown"
                                            data-bs-display="static"
                                            aria-expanded="false"
                                        >
                                            <svg
                                                aria-hidden="true"
                                                viewBox="0 0 16 16"
                                                width="14"
                                                height="14"
                                                fill="currentColor"
                                            >
                                                <path
                                                    d="M8 1.25a.75.75 0 0 1 .72.54l.7 2.35 2.35.7a.75.75 0 0 1 0 1.44l-2.35.7-.7 2.35a.75.75 0 0 1-1.44 0l-.7-2.35-2.35-.7a.75.75 0 0 1 0-1.44l2.35-.7.7-2.35A.75.75 0 0 1 8 1.25Zm4.75 7.5a.5.5 0 0 1 .48.36l.3 1.01 1.01.3a.5.5 0 0 1 0 .96l-1.01.3-.3 1.01a.5.5 0 0 1-.96 0l-.3-1.01-1.01-.3a.5.5 0 0 1 0-.96l1.01-.3.3-1.01a.5.5 0 0 1 .48-.36Z"
                                                />
                                            </svg>
                                            Element Presets
                                        </button>

                                        <ul
                                            class="dropdown-menu dropdown-menu-end creator-preset-menu"
                                        >
                                            <li>
                                                <h6 class="dropdown-header">
                                                    Common element presets
                                                </h6>
                                            </li>

                                            <li
                                                v-for="preset in elementPresetLibrary"
                                                :key="preset.id"
                                            >
                                                <button
                                                    type="button"
                                                    class="dropdown-item"
                                                    @click="
                                                        applyElementPreset(
                                                            preset
                                                        )
                                                    "
                                                >
                                                    <span class="fw-semibold">{{
                                                        preset.label
                                                    }}</span>
                                                </button>
                                            </li>
                                        </ul>
                                    </div>

                                    <button
                                        type="button"
                                        class="btn btn-sm btn-outline-secondary creator-toolbar-button"
                                        :disabled="selectedIndex === 0"
                                        aria-label="Move element up"
                                        @click="moveElementUp(selectedIndex)"
                                    >
                                        <svg
                                            aria-hidden="true"
                                            viewBox="0 0 16 16"
                                            class="creator-button-icon"
                                        >
                                            <path
                                                fill="currentColor"
                                                d="M8 2.5L3.5 7h3v6h3V7h3L8 2.5z"
                                            />
                                        </svg>
                                        <span>Move Up</span>
                                    </button>
                                    <button
                                        type="button"
                                        class="btn btn-sm btn-outline-secondary creator-toolbar-button"
                                        :disabled="
                                            selectedIndex ===
                                            elements.length - 1
                                        "
                                        aria-label="Move element down"
                                        @click="moveElementDown(selectedIndex)"
                                    >
                                        <svg
                                            aria-hidden="true"
                                            viewBox="0 0 16 16"
                                            class="creator-button-icon"
                                        >
                                            <path
                                                fill="currentColor"
                                                d="M8 13.5L12.5 9h-3V3h-3v6h-3L8 13.5z"
                                            />
                                        </svg>
                                        <span>Move Down</span>
                                    </button>
                                    <button
                                        type="button"
                                        class="btn btn-sm btn-outline-secondary creator-toolbar-button creator-icon-action"
                                        aria-label="Duplicate element"
                                        title="Duplicate element"
                                        @click="duplicateElement(selectedIndex)"
                                    >
                                        <svg
                                            aria-hidden="true"
                                            viewBox="0 0 16 16"
                                            class="creator-button-icon"
                                        >
                                            <path
                                                d="M4 1.5A1.5 1.5 0 0 0 2.5 3v8A1.5 1.5 0 0 0 4 12.5h1v-1H4a.5.5 0 0 1-.5-.5V3a.5.5 0 0 1 .5-.5h6a.5.5 0 0 1 .5.5v1h1V3A1.5 1.5 0 0 0 10 1.5H4z"
                                            />
                                            <path
                                                d="M7 4.5A1.5 1.5 0 0 0 5.5 6v7A1.5 1.5 0 0 0 7 14.5h5A1.5 1.5 0 0 0 13.5 13V6A1.5 1.5 0 0 0 12 4.5H7zM6.5 6a.5.5 0 0 1 .5-.5h5a.5.5 0 0 1 .5.5v7a.5.5 0 0 1-.5.5H7a.5.5 0 0 1-.5-.5V6z"
                                            />
                                        </svg>
                                    </button>
                                    <button
                                        type="button"
                                        class="btn btn-sm btn-outline-danger creator-toolbar-button"
                                        aria-label="Delete element"
                                        @click="removeElement(selectedIndex)"
                                    >
                                        <svg
                                            aria-hidden="true"
                                            viewBox="0 0 16 16"
                                            class="creator-button-icon"
                                        >
                                            <path
                                                fill="currentColor"
                                                d="M6 2h4l1 1h3v2H2V3h3l1-1zm-1 4h1v6H5V6zm3 0h1v6H8V6zm3 0h1v6h-1V6zM4 14h8a1 1 0 0 0 1-1V5H3v8a1 1 0 0 0 1 1z"
                                            />
                                        </svg>
                                        <span>Delete</span>
                                    </button>
                                </div>

                                <div class="mt-3">
                                    <ElementEditor
                                        :element-index="selectedIndex"
                                    />
                                </div>
                            </template>

                            <div
                                v-else
                                class="creator-empty-state text-center text-muted fst-italic"
                            >
                                {{
                                    elements.length === 0
                                        ? "Add an element to get started."
                                        : "Select an element to edit it."
                                }}
                            </div>
                        </div>
                    </div>
                </section>

                <aside class="creator-utility-pane d-grid">
                    <div class="card creator-surface-card creator-panel-card">
                        <div
                            class="card-header d-flex justify-content-center align-items-center position-relative"
                        >
                            <span
                                class="fw-semibold small text-uppercase text-muted"
                                >Validation</span
                            >
                            <div class="creator-card-info-wrap">
                                <button
                                    type="button"
                                    class="creator-card-info-btn"
                                    aria-label="About the Validation panel: Shows errors in your quest definition. All errors must be resolved before exporting."
                                >
                                    <svg
                                        aria-hidden="true"
                                        viewBox="0 0 16 16"
                                        width="15"
                                        height="15"
                                        fill="currentColor"
                                    >
                                        <path
                                            d="M16 8A8 8 0 1 1 0 8a8 8 0 0 1 16 0zM8 4a.905.905 0 0 0-.9.995l.35 3.507a.552.552 0 0 0 1.1 0l.35-3.507A.905.905 0 0 0 8 4zm.002 6a1 1 0 1 0 0 2 1 1 0 0 0 0-2z"
                                        />
                                    </svg>
                                </button>
                                <div
                                    role="tooltip"
                                    class="creator-card-tooltip"
                                >
                                    Shows errors in your quest definition. All
                                    errors must be resolved before exporting.
                                </div>
                            </div>
                        </div>
                        <div class="card-body creator-validation-body">
                            <ValidationBanner />
                        </div>
                    </div>

                    <div class="card creator-surface-card creator-panel-card">
                        <div
                            class="card-header d-flex justify-content-center align-items-center position-relative"
                        >
                            <span
                                class="fw-semibold small text-uppercase text-muted"
                                >JSON Preview</span
                            >
                            <div class="creator-card-info-wrap">
                                <button
                                    type="button"
                                    class="creator-card-info-btn"
                                    aria-label="About the JSON Preview panel: A live preview of your quest definition in the machine-readable format that AVIV ScoutRoute reads and turns into the quest forms shown to data collectors."
                                >
                                    <svg
                                        aria-hidden="true"
                                        viewBox="0 0 16 16"
                                        width="15"
                                        height="15"
                                        fill="currentColor"
                                    >
                                        <path
                                            d="M16 8A8 8 0 1 1 0 8a8 8 0 0 1 16 0zM8 4a.905.905 0 0 0-.9.995l.35 3.507a.552.552 0 0 0 1.1 0l.35-3.507A.905.905 0 0 0 8 4zm.002 6a1 1 0 1 0 0 2 1 1 0 0 0 0-2z"
                                        />
                                    </svg>
                                </button>
                                <div
                                    role="tooltip"
                                    class="creator-card-tooltip"
                                >
                                    A live preview of your quest definition in
                                    the machine-readable format that AVIV
                                    ScoutRoute reads and turns into the quest
                                    forms shown to data collectors.
                                </div>
                            </div>
                        </div>
                        <div class="card-body">
                            <JsonPreview :minified="minifyJson" />
                        </div>
                    </div>

                    <div class="card creator-surface-card creator-panel-card">
                        <div
                            class="card-header d-flex justify-content-center align-items-center position-relative"
                        >
                            <span
                                class="fw-semibold small text-uppercase text-muted"
                                >Export</span
                            >
                            <div class="creator-card-info-wrap">
                                <button
                                    type="button"
                                    class="creator-card-info-btn"
                                    aria-label="About the Export panel: Download your quest definition as a JSON file, or copy it to the clipboard."
                                >
                                    <svg
                                        aria-hidden="true"
                                        viewBox="0 0 16 16"
                                        width="15"
                                        height="15"
                                        fill="currentColor"
                                    >
                                        <path
                                            d="M16 8A8 8 0 1 1 0 8a8 8 0 0 1 16 0zM8 4a.905.905 0 0 0-.9.995l.35 3.507a.552.552 0 0 0 1.1 0l.35-3.507A.905.905 0 0 0 8 4zm.002 6a1 1 0 1 0 0 2 1 1 0 0 0 0-2z"
                                        />
                                    </svg>
                                </button>
                                <div
                                    role="tooltip"
                                    class="creator-card-tooltip"
                                >
                                    Download your quest definition as a JSON
                                    file, or copy it to the clipboard.
                                </div>
                            </div>
                        </div>
                        <div class="card-body">
                            <ExportPanel v-model:minified="minifyJson" />
                        </div>
                    </div>
                </aside>
            </div>
        </section>
    </div>
</template>

<style scoped>
.creator-workspace {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 0.5rem;
    padding: 0.25rem;
}

.creator-sidebar,
.creator-main {
    min-height: 0;
    min-width: 0;
}

.creator-sidebar {
    display: flex;
    flex-direction: column;
    overflow: visible;
}

.creator-tree-row {
    display: flex;
    align-items: center;
    gap: 0.5rem;
}

.creator-tree-icon-shell {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 2rem;
    height: 2rem;
    flex-shrink: 0;
    border-radius: 50%;
    overflow: hidden;
}

.creator-tree-icon-art,
.creator-tree-icon-placeholder {
    width: 100%;
    height: 100%;
}

.creator-editor-actions {
    row-gap: 0.5rem;
}

.creator-toolbar-button {
    display: inline-flex;
    align-items: center;
    gap: 0.45rem;
}

.creator-button-icon {
    width: 0.95rem;
    height: 0.95rem;
    flex-shrink: 0;
}

.creator-preset-menu {
    min-width: 21rem;
}

.creator-tree-toggle {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 2rem;
    height: 2rem;
}

.creator-tree-toggle-placeholder {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    pointer-events: none;
}

.element-list-button,
.quest-tree-button {
    width: 100%;
    min-width: 0;
    color: inherit;
    text-align: left;
}

.element-list-button {
    padding: 0.45rem 0.55rem;
}

.quest-tree-button {
    display: flex;
    align-items: center;
    gap: 0.35rem;
    padding: 0.3rem 0.45rem;
    overflow: hidden;
    font-size: 0.9rem;
}

.quest-tree-button .text-truncate {
    min-width: 0;
    flex: 1 1 0;
}

.quest-tree-list {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 0.35rem;
    margin: 0.3rem 0 0 0.875rem;
    padding-left: 0.225rem;
}

.quest-tree-list-item {
    display: flex;
    align-items: center;
    gap: 0.15rem;
    min-width: 0;
    padding-left: 0.2rem;
}

.quest-tree-list-item .creator-drag-handle {
    flex-shrink: 0;
    width: 0.95rem;
    height: 0.95rem;
    margin-left: -0.25rem;
}

.creator-main-layout {
    display: grid;
    gap: 0.5rem;
}

.creator-editor-pane,
.creator-utility-pane {
    min-width: 0;
}

.creator-editor-pane,
.creator-definition-tools,
.creator-utility-pane {
    display: grid;
    gap: var(--creator-section-gap);
}

@media (min-width: 992px) {
    /*
     * Layout philosophy: creator-workspace is the ONE scroll container.
     * creator-sidebar is sticky within it. creator-main has NO overflow
     * so card box-shadows bleed freely across column gaps without clipping.
     */
    .creator-workspace {
        container-type: size; /* enable cqh for sidebar height auto-adaptation */
        grid-template-columns: minmax(280px, 320px) minmax(0, 1fr);
        height: 100%;
        padding: 0.45rem;
        gap: var(--creator-section-gap);
        overflow-y: auto;
        overflow-x: clip;
        overflow-clip-margin: 3rem; /* allow card shadows to bleed past the left/right workspace edge */
        align-items: start; /* rows grow to content, not forced equal height */
    }

    .creator-sidebar {
        position: sticky;
        top: 0;
        /* 100cqh = workspace height — auto-adapts as navbar/footer heights change;
           subtract 2×1.25rem workspace padding to fit exactly within the content area */
        height: calc(100cqh - 2.5rem);
    }

    .creator-sidebar-scroll {
        flex: 1 1 0;
        min-height: 0;
        overflow-y: auto;
        overflow-x: hidden;
    }

    /* creator-main: no overflow — shadows render freely */
    .creator-main {
        overflow: visible;
    }

    .creator-main-layout {
        grid-template-columns: minmax(0, 1.45fr) minmax(320px, 0.9fr);
        align-items: start;
        padding-bottom: 1rem;
        gap: var(--creator-section-gap);
    }

    /* clip button hover-glows to utility card boundaries without affecting the editor card.
       the validation body opts out so its max-height + overflow-y scrollbar still work. */
    .creator-utility-pane .card-body:not(.creator-validation-body) {
        overflow: hidden;
    }
}

.creator-card-info-wrap {
    position: static;
    flex: 0 0 auto;
    transform: none;
    z-index: 2;
}

.creator-card-info-wrap.creator-card-info-inline {
    position: relative;
    top: auto;
    right: auto;
    display: inline-flex;
    flex: 0 0 auto;
    transform: none;
}

.creator-panel-heading {
    position: relative;
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    min-width: 0;
}

.creator-panel-heading h2 {
    flex: 0 0 auto;
}

.creator-panel-heading .creator-card-info-wrap {
    order: -1;
}

.card-header > .creator-card-info-wrap,
.creator-sidebar-header > .creator-card-info-wrap {
    order: -1;
}

.creator-card-info-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 1.25rem;
    height: 1.25rem;
    border: none;
    background: transparent;
    color: var(--bs-secondary-color);
    cursor: pointer;
    border-radius: 50%;
    padding: 0;
}

.creator-card-info-btn:hover {
    color: var(--creator-primary);
}

.creator-card-info-btn:focus-visible {
    color: var(--creator-primary);
    outline: 2px solid var(--creator-focus-ring);
    outline-offset: 1px;
}

.creator-card-tooltip {
    visibility: hidden;
    opacity: 0;
    position: absolute;
    left: 50%;
    right: auto;
    top: calc(100% + 6px);
    transform: translateX(-50%);
    min-width: 14rem;
    max-width: 22rem;
    background-color: var(--creator-surface-muted);
    background-image: none;
    border: 1px solid var(--creator-surface-border);
    border-radius: 6px;
    padding: 0.5rem 0.625rem;
    font-size: 0.75rem;
    line-height: 1.5;
    color: var(--bs-body-color);
    z-index: 1060;
    isolation: isolate;
    text-align: left;
    font-weight: 400;
    text-transform: none;
    letter-spacing: normal;
    white-space: normal;
    pointer-events: none;
}

.creator-card-info-wrap:hover .creator-card-tooltip,
.creator-card-info-wrap:focus-within .creator-card-tooltip {
    visibility: visible;
    opacity: 1;
    pointer-events: auto;
}

.creator-panel-card:has(.creator-card-info-wrap:hover),
.creator-panel-card:has(.creator-card-info-wrap:focus-within),
.creator-sidebar:has(.creator-card-info-wrap:hover),
.creator-sidebar:has(.creator-card-info-wrap:focus-within) {
    position: relative;
    z-index: 1070;
}

/* Ensure card-header stacks above card-body within backdrop-filter stacking context */
.card-header,
.creator-sidebar-header {
    position: relative;
    z-index: 1;
}

.creator-validation-body {
    max-height: min(20rem, 45vh);
    overflow-y: auto;
    overflow-x: hidden;
}
</style>
