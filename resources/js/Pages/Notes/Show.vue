<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, useForm } from '@inertiajs/vue3';

const props = defineProps({
    note: {
        type: Object,
        required: true,
    },
});

const form = useForm({});

const deleteNote = () => {
    if (confirm('Are you sure you want to delete this note?')) {
        form.delete(route('notes.destroy', props.note.id));
    }
};
</script>

<template>
    <Head :title="note.title" />

    <AuthenticatedLayout>
        <template #header>
            <div class="flex items-center justify-between">
                <h2 class="text-xl font-semibold leading-tight text-gray-800 dark:text-gray-200">
                    {{ note.title }}
                </h2>
                <div class="flex gap-x-2">
                    <Link
                        :href="route('notes.index')"
                        class="rounded-md bg-gray-600 px-4 py-2 text-sm font-semibold text-white shadow-sm hover:bg-gray-500 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-gray-600"
                    >
                        Back to List
                    </Link>
                    <Link
                        :href="route('notes.edit', note.id)"
                        class="rounded-md bg-indigo-600 px-4 py-2 text-sm font-semibold text-white shadow-sm hover:bg-indigo-500 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600"
                    >
                        Edit
                    </Link>
                    <button
                        @click="deleteNote"
                        class="rounded-md bg-red-600 px-4 py-2 text-sm font-semibold text-white shadow-sm hover:bg-red-500 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-600"
                    >
                        Delete
                    </button>
                 </div>
            </div>
        </template>

        <div class="py-12">
            <div class="mx-auto max-w-7xl sm:px-6 lg:px-8">
                <div class="overflow-hidden bg-white shadow-sm sm:rounded-lg dark:bg-gray-800">
                    <div class="p-6 text-gray-900 dark:text-gray-100">
                        <div class="whitespace-pre-wrap text-lg">{{ note.content }}</div>
                        <div class="mt-8 text-sm text-gray-500 dark:text-gray-400">
                            <strong>Created:</strong> {{ new Date(note.created_at).toLocaleString() }}<br>
                            <strong>Last Updated:</strong> {{ new Date(note.updated_at).toLocaleString() }}
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
